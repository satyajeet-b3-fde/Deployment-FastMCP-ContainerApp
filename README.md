# FastMCP Calculator Server on Azure Container Apps

A small MCP server with four tools: `add`, `subtract`, `multiply` and `divide`. This guide builds it as a Docker image, pushes the image to Azure Container Registry (ACR), and runs it in Azure Container Apps.

```
VS Code -> Docker image -> ACR -> Azure Container Apps -> https://<app-url>/mcp -> MCP client / agent
```

## Names used in this guide

| Item | Value |
|---|---|
| Resource group | `rg-calculator-demo` |
| Region | Switzerland North |
| Container registry | `satyecalculatoracr` (must be globally unique, so choose your own) |
| Image | `calculator-mcp:v1` |
| Container app | `calculator-environment` |
| Port | `8000` |
| Live endpoint | `https://calculator-environment.nicegrass-227f97e1.switzerlandnorth.azurecontainerapps.io/mcp` |

If you use different names, replace them in every command below.

## Prerequisites

- An Azure subscription where you can create resources and assign roles
- VS Code
- Python 3.12 or later
- Docker Desktop, running
- Azure CLI

Check the tools in the VS Code terminal (**Terminal > New Terminal**):

```powershell
python --version
docker --version
az version
```

## Project files

| File | Purpose |
|---|---|
| `calculator-mcp/server.py` | The MCP server and its four tools |
| `calculator-mcp/requirements.txt` | Python dependency (`fastmcp`) |
| `calculator-mcp/Dockerfile` | Instructions for building the image |

All terminal commands below are for PowerShell and run from the `calculator-mcp` folder (`cd calculator-mcp`).

---

## Part 1: Run and test locally (VS Code terminal)

### 1. Create the virtual environment

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

The prompt now starts with `(.venv)`. Activate the environment again in every new terminal.

### 2. Run the server without Docker (optional)

Port 8000 must be free.

```powershell
python server.py
```

In a second terminal:

```powershell
.\.venv\Scripts\Activate.ps1
fastmcp list http://localhost:8000/mcp
```

Press `Ctrl+C` in the first terminal to stop the server.

### 3. Build the Docker image

```powershell
docker build -t calculator-mcp:v1 .
docker images calculator-mcp
```

### 4. Run and test the container

This maps port 8010 on your computer to port 8000 in the container, which avoids clashing with anything already using 8000.

```powershell
docker run -d -p 8010:8000 --name calculator calculator-mcp:v1
docker logs calculator
fastmcp list http://localhost:8010/mcp
fastmcp call http://localhost:8010/mcp add a=2 b=3
```

The last command should return a result of `5.0`.

### 5. Remove the local container

```powershell
docker stop calculator
docker rm calculator
```

---

## Part 2: Create the container registry (Azure portal)

1. Sign in to <https://portal.azure.com>.
2. Search for **Container registries** and select **Create**.
3. Fill in the **Basics** tab:

   | Setting | Value |
   |---|---|
   | Subscription | Your subscription |
   | Resource group | **Create new** > `rg-calculator-demo` |
   | Registry name | `satyecalculatoracr` |
   | Location | Switzerland North |
   | Pricing plan / SKU | Basic |

4. Select **Review + create**, then **Create**.
5. When deployment finishes, select **Go to resource** and note the **Login server**: `satyecalculatoracr.azurecr.io`.

---

## Part 3: Push the image to ACR (VS Code terminal)

### 1. Sign in to Azure

```powershell
az login
az account show --output table
```

If the wrong subscription is active:

```powershell
az account set --subscription "YOUR_SUBSCRIPTION_ID"
```

### 2. Sign in to the registry, then tag and push

```powershell
az acr login --name satyecalculatoracr
docker tag calculator-mcp:v1 satyecalculatoracr.azurecr.io/calculator-mcp:v1
docker push satyecalculatoracr.azurecr.io/calculator-mcp:v1
```

### 3. Confirm the image is there

```powershell
az acr repository list --name satyecalculatoracr --output table
az acr repository show-tags --name satyecalculatoracr --repository calculator-mcp --output table
```

You can also check in the portal: open the registry, then **Services > Repositories > calculator-mcp**.

---

## Part 4: Create the container app (Azure portal)

Portal labels change from time to time, so yours may differ slightly.

### 1. Basics tab

Search for **Container Apps**, select **Create > Container App**, and fill in:

| Setting | Value |
|---|---|
| Subscription | Your subscription |
| Resource group | `rg-calculator-demo` |
| Container app name | `calculator-environment` |
| Deployment source | Container image |
| Region | Switzerland North |
| Container Apps environment | Accept the new one offered, or select **Create new** and name it |

The app name becomes the first part of the URL and cannot be changed later. A clearer name for a new deployment is `calculator-mcp-app`.

The **environment** is the hosting boundary that one or more container apps run in. The **container app** is your application.

### 2. Container tab

Clear **Use quickstart image** if it is selected, then set:

| Setting | Value |
|---|---|
| Image source | Azure Container Registry |
| Registry | `satyecalculatoracr.azurecr.io` |
| Image | `calculator-mcp` |
| Image tag | `v1` |
| Authentication type | Managed identity |
| Managed identity | The environment's system-assigned identity |
| CPU and memory | 0.25 vCPU, 0.5 Gi |

The identity needs the **AcrPull** role on the registry. If the portal does not assign it for you, see [Image pull fails](#image-pull-fails).

Leave the command and arguments empty. The Dockerfile already starts `python server.py`.

### 3. Ingress tab

| Setting | Value |
|---|---|
| Ingress | Enabled |
| Ingress traffic | Accepting traffic from anywhere |
| Ingress type | HTTP |
| Transport | Auto |
| Target port | `8000` |

### 4. Create the app

1. Select **Review + create**, then **Create**.
2. When deployment finishes, select **Go to resource**.

### 5. Set the replicas

1. Open **Application > Scale** (called **Scale and replicas** in some versions).
2. Set both minimum and maximum replicas to `1`.
3. Save. This creates a new revision.

A minimum of 1 keeps the app always running, so there is no cold start, but it also incurs charges while idle. Keep the maximum at 1 for this lab: the server holds MCP sessions in memory, so a request that reaches a different replica can fail.

### 6. Copy the URL

On the **Overview** page, copy the **Application URL** and add `/mcp` to the end:

```
https://calculator-environment.nicegrass-227f97e1.switzerlandnorth.azurecontainerapps.io/mcp
```

---

## Part 5: Test the Azure endpoint

### VS Code terminal

```powershell
$url = "https://calculator-environment.nicegrass-227f97e1.switzerlandnorth.azurecontainerapps.io/mcp"
fastmcp list $url
fastmcp call $url add a=2 b=3
fastmcp call $url subtract a=9 b=4
fastmcp call $url multiply a=6 b=7
fastmcp call $url divide a=10 b=4
```

Expected output of `fastmcp list`:

```text
(.venv) PS> fastmcp list https://calculator-environment.nicegrass-227f97e1.switzerlandnorth.azurecontainerapps.io/mcp
Tools (4)

  add(a: float, b: float) -> float
    Add two numbers.

  subtract(a: float, b: float) -> float
    Subtract the second number from the first.

  multiply(a: float, b: float) -> float
    Multiply two numbers.

  divide(a: float, b: float) -> float
    Divide the first number by the second.
```

Expected results of the four `fastmcp call` commands: `5.0`, `5.0`, `42.0` and `2.5`.

### MCP Inspector (requires Node.js)

```powershell
npx @modelcontextprotocol/inspector
```

1. Open the address printed in the terminal, if the browser does not open by itself.
2. Set the transport type to **Streamable HTTP**.
3. Paste the `/mcp` URL and select **Connect**.
4. Open **Tools**, select **List Tools**, choose a tool, enter values and run it.

### What a browser shows

| Path | Result | Reason |
|---|---|---|
| `/docs` | 404 Not Found | Swagger is a FastAPI feature. This is a FastMCP server. |
| `/` | 404 Not Found | Nothing is served there. |
| `/mcp` | An error such as "Missing session ID" | The endpoint expects an MCP client, not a browser. |

---

## Part 6: Connect an agent (Microsoft Agent Framework)

In your agent application, replace the local MCP URL with the Azure one:

```python
# Local development
url = "http://localhost:8010/mcp"

# Azure deployment
url = "https://calculator-environment.nicegrass-227f97e1.switzerlandnorth.azurecontainerapps.io/mcp"
```

---

## Deploy a new version

Use a new tag each time so that you can tell versions apart and roll back.

**VS Code terminal:**

```powershell
docker build -t satyecalculatoracr.azurecr.io/calculator-mcp:v2 .
az acr login --name satyecalculatoracr
docker push satyecalculatoracr.azurecr.io/calculator-mcp:v2
```

**Azure portal:**

1. Open the container app and go to **Application > Revisions and replicas**.
2. Select **Create new revision**.
3. Select the container, change the image tag to `v2`, and save.
4. Select **Create**.

**Or do the portal part from the terminal:**

```powershell
az containerapp update --name calculator-environment --resource-group rg-calculator-demo --image satyecalculatoracr.azurecr.io/calculator-mcp:v2
```

---

## Troubleshooting

### `fastmcp` is not recognized

The virtual environment is not active, or FastMCP is not installed in it:

```powershell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### `Activate.ps1` cannot be loaded because running scripts is disabled

Allow scripts for the current terminal only, then activate again:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
```

### Port is already allocated

Find the container using it, or choose another host port such as `-p 8020:8000`:

```powershell
docker ps
```

### Container name is already in use

```powershell
docker rm -f calculator
```

### Image pull fails

Give the identity permission to pull from the registry:

1. Open the registry in the portal and go to **Access control (IAM)**.
2. Select **Add > Add role assignment**.
3. Choose the **AcrPull** role.
4. Under **Members**, choose **Managed identity** and select the Container Apps environment's identity.
5. Select **Review + assign**, wait a few minutes, then create a new revision.

### The app does not respond

Check these in the portal:

- **Monitoring > Log stream** for Python errors
- **Application > Revisions and replicas** for a running, healthy revision
- **Networking > Ingress** for target port `8000` and external traffic

Or from the terminal:

```powershell
az containerapp logs show --name calculator-environment --resource-group rg-calculator-demo --tail 50
```

---

## Security and cost

- **The endpoint is public and has no authentication.** Anyone with the URL can call it. Add authentication before using this pattern for anything beyond a lab.
- **Pin the dependency for repeatable builds.** For example, `fastmcp==4.2.11` in `requirements.txt`.
- **Do not commit secrets or `.venv`** to source control.
- **The registry and the running app incur charges** until you delete them.

## Clean up

Deleting the resource group permanently removes everything in it. Check its contents first.

**Azure portal:** open **Resource groups > rg-calculator-demo**, review the resources, select **Delete resource group**, type the name and confirm.

**Or from the VS Code terminal:**

```powershell
az resource list --resource-group rg-calculator-demo --output table
az group delete --name rg-calculator-demo
```

## Checklist

- [ ] Create `server.py`, `requirements.txt` and `Dockerfile`
- [ ] Create the virtual environment and install dependencies
- [ ] Build the Docker image and test it locally
- [ ] Create the container registry
- [ ] Tag and push the image
- [ ] Create the container app and its environment
- [ ] Set ingress to target port 8000
- [ ] Test the remote `/mcp` endpoint
- [ ] Connect the endpoint to an agent
- [ ] Delete the resource group when finished
