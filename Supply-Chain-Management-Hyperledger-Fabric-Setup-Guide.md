# Supply Chain Management on Hyperledger Fabric (WSL 2 \+ Fabric CA \+ Go)

This guide sets up a **fresh, isolated WSL 2 profile** (`UbuntuSupplyChain`) and a clean Linux account (`abdul`) on Windows to run a **Hyperledger Fabric** supply chain application with **Fabric CA**, **Docker**, **Docker Compose**, and **Go chaincode**.

The project covers:

* Registering product batches on the ledger

* Validating shipment quantities during transfers

* Requiring the receiving party to confirm each handoff

* Viewing full batch audit history

* Locating recalled batches and blocking further dispatch

> **Why a new WSL profile and clean paths?** Using a dedicated distribution name (`UbuntuSupplyChain`) and a clean Linux username (`abdul`) keeps exam practice isolated from prior WSL distributions. Keeping all workspace folders under `/home/abdul` (without spaces or hyphens in folder names) avoids slow `/mnt/c` cross-filesystem I/O and prevents broken shell paths.

> **Practical reality check:** Network downloads (Docker APT packages, `install-fabric.sh`, and Go modules) and WSL 2 session states can vary across machines. Follow the verification checks after each step so you catch any issue immediately rather than mid-deployment.

## Prerequisites

* Windows 10 or Windows 11 (64-bit) with **Hardware Virtualization** enabled in BIOS/UEFI (`Virtualization: Enabled` in Task Manager \> Performance \> CPU)

* Internet access for downloading WSL, Ubuntu, Docker packages, Go, and Hyperledger Fabric binaries/images

## Step 1: Create a Fresh WSL 2 Profile (`UbuntuSupplyChain`)

Open **Windows PowerShell as Administrator** and run each command line by line:

```sh
wsl --install -d Ubuntu-24.04 --name UbuntuSupplyChain
wsl --set-default-version 2
wsl --list --verbose
```

If Windows prompts you to restart your computer to finish enabling WSL or Virtual Machine Platform, **restart Windows**, then open **PowerShell** and launch your new profile:

```sh
wsl -d UbuntuSupplyChain
```

During first launch of `UbuntuSupplyChain`, create a clean Linux username and password with no spaces or hyphens:

* **Username:** `abdul`

* **Password:** *(enter and confirm your password)*

### Verification — Step 1

Confirm `UbuntuSupplyChain` is registered on WSL version `2` (from PowerShell) and your Linux shell is inside `/home/abdul`:

```sh
cd /home/abdul
pwd
whoami
```

## Step 2: Install Base Packages, Go, and Docker Engine

Inside the `UbuntuSupplyChain` terminal as `abdul`, run each command one by one:

```sh
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get install -y ca-certificates curl git gnupg golang-go jq
```

Add Docker's official GPG key and APT repository using `/etc/os-release` (`VERSION_CODENAME`), avoiding `lsb-release` and malformed repository entries:

```sh
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
. /etc/os-release && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu ${VERSION_CODENAME} stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Add `abdul` to the `docker` group and activate the new group membership in your current shell session (`usermod` updates `/etc/group` on disk, while `newgrp docker` applies it immediately without needing a full logout):

```sh
sudo usermod -aG docker "$USER"
newgrp docker
```

Create a `docker-compose` wrapper so scripts that call `docker-compose` work seamlessly with Docker Compose v2:

```sh
printf '#!/usr/bin/env bash\nexec docker compose "$@"\n' | sudo tee /usr/local/bin/docker-compose > /dev/null
sudo chmod +x /usr/local/bin/docker-compose
```

### Verification — Step 2

Start Docker, confirm `docker` appears in `groups` so `docker ps` can access `/var/run/docker.sock`, and run all tool version checks together:

```sh
groups
sudo service docker start
docker ps
docker --version && docker compose version && docker-compose version && go version && jq --version
```

## Step 3: Download Hyperledger Fabric, Fabric CA, and `fabric-samples`

Ensure the Docker daemon is running, then create a clean workspace folder with no spaces or hyphens (`/home/abdul/fabriclab`):

```sh
sudo service docker start
mkdir -p /home/abdul/fabriclab
cd /home/abdul/fabriclab
curl -sSLO https://raw.githubusercontent.com/hyperledger/fabric/main/scripts/install-fabric.sh
chmod +x install-fabric.sh
./install-fabric.sh binary docker samples
```

Add Fabric binaries and `FABRIC_CFG_PATH` to `/home/abdul/.bashrc` using clean, unspaced paths:

```sh
echo 'export PATH="$PATH:/home/abdul/fabriclab/fabric-samples/bin"' >> /home/abdul/.bashrc
echo 'export FABRIC_CFG_PATH="/home/abdul/fabriclab/fabric-samples/config"' >> /home/abdul/.bashrc
source /home/abdul/.bashrc
```

### Verification — Step 3

Run all Fabric binary version checks together and verify the binaries directory and Docker images:

```sh
peer version && fabric-ca-client version && configtxgen --version
ls -la /home/abdul/fabriclab/fabric-samples/bin
docker images
```

## Step 4: Write the Go Supply Chain Chaincode

Create the Go chaincode directory at `/home/abdul/fabriclab/supplychaincc` (no spaces or hyphens in folder names) and remove any partial `main.go` before writing:

```sh
mkdir -p /home/abdul/fabriclab/supplychaincc
cd /home/abdul/fabriclab/supplychaincc
rm -f main.go
go mod init supplychaincc
go get github.com/hyperledger/fabric-contract-api-go@v1.2.2
```

> **Tip against terminal paste truncation (\> 5 KB):** Windows Terminal / WSL prompts can drop or garble lines when pasting more than 5 KB at once. Write `main.go` in **two smaller blocks** (`Part 1` with `>` and `Part 2` with `>>`) so every line writes cleanly without triggering a multi-kilobyte paste warning.

### Part 1 of `main.go` (Structs, Helpers, and `RegisterBatch`)

```sh
cat << 'EOF' > /home/abdul/fabriclab/supplychaincc/main.go
package main

import (
	"encoding/json"
	"fmt"
	"time"

	"github.com/hyperledger/fabric-contract-api-go/contractapi"
)

type SupplyChainContract struct {
	contractapi.Contract
}

type Batch struct {
	BatchID         string `json:"batchId"`
	SKU             string `json:"sku"`
	Quantity        int    `json:"quantity"`
	CurrentHolder   string `json:"currentHolder"`
	PendingReceiver string `json:"pendingReceiver"`
	PendingQuantity int    `json:"pendingQuantity"`
	Status          string `json:"status"`
	RecallReason    string `json:"recallReason"`
	UpdatedAt       string `json:"updatedAt"`
}

type BatchHistoryItem struct {
	TxID      string `json:"txId"`
	Timestamp string `json:"timestamp"`
	IsDelete  bool   `json:"isDelete"`
	Value     *Batch `json:"value"`
}

func (s *SupplyChainContract) batchExists(ctx contractapi.TransactionContextInterface, batchID string) (bool, error) {
	data, err := ctx.GetStub().GetState(batchID)
	if err != nil {
		return false, fmt.Errorf("failed to read batch %s: %w", batchID, err)
	}
	return data != nil, nil
}

func (s *SupplyChainContract) getBatchInternal(ctx contractapi.TransactionContextInterface, batchID string) (*Batch, error) {
	data, err := ctx.GetStub().GetState(batchID)
	if err != nil {
		return nil, fmt.Errorf("failed to get batch %s: %w", batchID, err)
	}
	if data == nil {
		return nil, fmt.Errorf("batch %s does not exist", batchID)
	}
	var batch Batch
	if err := json.Unmarshal(data, &batch); err != nil {
		return nil, fmt.Errorf("failed to unmarshal batch %s: %w", batchID, err)
	}
	return &batch, nil
}

func (s *SupplyChainContract) putBatch(ctx contractapi.TransactionContextInterface, batch *Batch) error {
	txTime, err := ctx.GetStub().GetTxTimestamp()
	if err == nil && txTime != nil {
		batch.UpdatedAt = time.Unix(txTime.Seconds, int64(txTime.Nanos)).UTC().Format(time.RFC3339)
	} else {
		batch.UpdatedAt = time.Now().UTC().Format(time.RFC3339)
	}

	payload, err := json.Marshal(batch)
	if err != nil {
		return fmt.Errorf("failed to marshal batch %s: %w", batch.BatchID, err)
	}
	return ctx.GetStub().PutState(batch.BatchID, payload)
}

func (s *SupplyChainContract) RegisterBatch(
	ctx contractapi.TransactionContextInterface,
	batchID string,
	sku string,
	quantity int,
	holder string,
) (*Batch, error) {
	if batchID == "" || sku == "" || holder == "" {
		return nil, fmt.Errorf("batchID, sku, and holder are required")
	}
	exists, err := s.batchExists(ctx, batchID)
	if err != nil {
		return nil, err
	}
	if exists {
		return nil, fmt.Errorf("batch %s already exists", batchID)
	}
	if quantity <= 0 {
		return nil, fmt.Errorf("quantity must be greater than 0")
	}

	batch := &Batch{
		BatchID:         batchID,
		SKU:             sku,
		Quantity:        quantity,
		CurrentHolder:   holder,
		PendingReceiver: "",
		PendingQuantity: 0,
		Status:          "ACTIVE",
		RecallReason:    "",
	}

	if err := s.putBatch(ctx, batch); err != nil {
		return nil, err
	}
	return batch, nil
}
EOF
```

### Part 2 of `main.go` (Transfers, Recall, Queries, and `main()`)

```sh
cat << 'EOF' >> /home/abdul/fabriclab/supplychaincc/main.go

func (s *SupplyChainContract) InitiateTransfer(
	ctx contractapi.TransactionContextInterface,
	batchID string,
	receiver string,
	transferQty int,
) (*Batch, error) {
	batch, err := s.getBatchInternal(ctx, batchID)
	if err != nil {
		return nil, err
	}
	if batch.Status == "RECALLED" {
		return nil, fmt.Errorf("batch %s is RECALLED; further dispatch is blocked", batchID)
	}
	if transferQty <= 0 || transferQty > batch.Quantity {
		return nil, fmt.Errorf("invalid transfer quantity %d for batch %s with available quantity %d", transferQty, batchID, batch.Quantity)
	}

	batch.PendingReceiver = receiver
	batch.PendingQuantity = transferQty
	batch.Status = "PENDING_TRANSFER"

	if err := s.putBatch(ctx, batch); err != nil {
		return nil, err
	}
	return batch, nil
}

func (s *SupplyChainContract) ConfirmTransfer(
	ctx contractapi.TransactionContextInterface,
	batchID string,
	receiver string,
) (*Batch, error) {
	batch, err := s.getBatchInternal(ctx, batchID)
	if err != nil {
		return nil, err
	}
	if batch.Status == "RECALLED" {
		return nil, fmt.Errorf("batch %s is RECALLED; transfer confirmation is blocked", batchID)
	}
	if batch.Status != "PENDING_TRANSFER" {
		return nil, fmt.Errorf("batch %s is not awaiting transfer confirmation", batchID)
	}
	if batch.PendingReceiver != receiver {
		return nil, fmt.Errorf("expected receiver %s, got %s", batch.PendingReceiver, receiver)
	}

	batch.CurrentHolder = receiver
	batch.Quantity = batch.PendingQuantity
	batch.PendingReceiver = ""
	batch.PendingQuantity = 0
	batch.Status = "DELIVERED"

	if err := s.putBatch(ctx, batch); err != nil {
		return nil, err
	}
	return batch, nil
}

func (s *SupplyChainContract) RecallBatch(
	ctx contractapi.TransactionContextInterface,
	batchID string,
	reason string,
) (*Batch, error) {
	batch, err := s.getBatchInternal(ctx, batchID)
	if err != nil {
		return nil, err
	}

	batch.Status = "RECALLED"
	batch.RecallReason = reason
	batch.PendingReceiver = ""
	batch.PendingQuantity = 0

	if err := s.putBatch(ctx, batch); err != nil {
		return nil, err
	}
	return batch, nil
}

func (s *SupplyChainContract) ReadBatch(
	ctx contractapi.TransactionContextInterface,
	batchID string,
) (*Batch, error) {
	return s.getBatchInternal(ctx, batchID)
}

func (s *SupplyChainContract) GetRecalledBatches(
	ctx contractapi.TransactionContextInterface,
) ([]*Batch, error) {
	queryString := `{"selector":{"status":"RECALLED"}}`
	resultsIterator, err := ctx.GetStub().GetQueryResult(queryString)
	if err != nil {
		return nil, fmt.Errorf("failed to query recalled batches: %w", err)
	}
	defer resultsIterator.Close()

	var recalled []*Batch
	for resultsIterator.HasNext() {
		queryResponse, err := resultsIterator.Next()
		if err != nil {
			return nil, err
		}
		var batch Batch
		if err := json.Unmarshal(queryResponse.Value, &batch); err != nil {
			return nil, err
		}
		recalled = append(recalled, &batch)
	}
	return recalled, nil
}

func (s *SupplyChainContract) GetBatchHistory(
	ctx contractapi.TransactionContextInterface,
	batchID string,
) ([]BatchHistoryItem, error) {
	historyIterator, err := ctx.GetStub().GetHistoryForKey(batchID)
	if err != nil {
		return nil, fmt.Errorf("failed to get history for batch %s: %w", batchID, err)
	}
	defer historyIterator.Close()

	var history []BatchHistoryItem
	for historyIterator.HasNext() {
		mod, err := historyIterator.Next()
		if err != nil {
			return nil, err
		}
		item := BatchHistoryItem{
			TxID:     mod.TxId,
			IsDelete: mod.IsDelete,
		}
		if mod.Timestamp != nil {
			item.Timestamp = time.Unix(mod.Timestamp.Seconds, int64(mod.Timestamp.Nanos)).UTC().Format(time.RFC3339)
		}
		if !mod.IsDelete && len(mod.Value) > 0 {
			var batch Batch
			if err := json.Unmarshal(mod.Value, &batch); err == nil {
				item.Value = &batch
			}
		}
		history = append(history, item)
	}
	return history, nil
}

func main() {
	chaincode, err := contractapi.NewChaincode(new(SupplyChainContract))
	if err != nil {
		panic(fmt.Sprintf("Error creating supply chain chaincode: %v", err))
	}
	if err := chaincode.Start(); err != nil {
		panic(fmt.Sprintf("Error starting supply chain chaincode: %v", err))
	}
}
EOF
```

Tidy modules, vendor dependencies so Docker builds offline cleanly, and run a test build to verify compilation:

```sh
cd /home/abdul/fabriclab/supplychaincc
go mod tidy
go mod vendor
go build . && rm -f supplychaincc
```

### Verification — Step 4

Confirm `main.go` compiles cleanly and `vendor/` is populated before deploying to Fabric:

```sh
cd /home/abdul/fabriclab/supplychaincc
go vet ./...
ls -la /home/abdul/fabriclab/supplychaincc/vendor
```

## Step 5: Start Fabric Network with Fabric CA and Deploy Chaincode

Make sure Docker is running, reset any previous test network state, create channel `supplychain` with **Fabric CA** (`-ca`) and CouchDB (`-s couchdb`), and deploy `supplychaincc`:

```sh
sudo service docker start
cd /home/abdul/fabriclab/fabric-samples/test-network
./network.sh down
./network.sh up createChannel -ca -c supplychain -s couchdb
./network.sh deployCC -c supplychain -ccn supplychaincc -ccp /home/abdul/fabriclab/supplychaincc -ccl go
```

### Verification — Step 5

Confirm the Fabric/CA/CouchDB containers are running and the chaincode definition is committed on `supplychain`:

```sh
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
export PATH="/home/abdul/fabriclab/fabric-samples/bin:$PATH"
export FABRIC_CFG_PATH="/home/abdul/fabriclab/fabric-samples/config"
export CORE_PEER_TLS_ENABLED=true
export CORE_PEER_LOCALMSPID="Org1MSP"
export CORE_PEER_ADDRESS="localhost:7051"
export CORE_PEER_MSPCONFIGPATH="/home/abdul/fabriclab/fabric-samples/test-network/organizations/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp"
export CORE_PEER_TLS_ROOTCERT_FILE="/home/abdul/fabriclab/fabric-samples/test-network/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt"
peer lifecycle chaincode querycommitted --channelID supplychain --name supplychaincc
```

## Step 6: Run Transactions and Inspect Clean Output

Create helper scripts `env_org1.sh` and `env_org2.sh` inside `/home/abdul/fabriclab/fabric-samples/test-network` with explicit paths and automatic discovery of `ORDERER_CA`:

```sh
cd /home/abdul/fabriclab/fabric-samples/test-network

cat << 'EOF' > /home/abdul/fabriclab/fabric-samples/test-network/env_org1.sh
export PATH="/home/abdul/fabriclab/fabric-samples/bin:$PATH"
export FABRIC_CFG_PATH="/home/abdul/fabriclab/fabric-samples/config"
export CORE_PEER_TLS_ENABLED=true
export CORE_PEER_LOCALMSPID="Org1MSP"
export CORE_PEER_ADDRESS="localhost:7051"
export CORE_PEER_MSPCONFIGPATH="/home/abdul/fabriclab/fabric-samples/test-network/organizations/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp"
export CORE_PEER_TLS_ROOTCERT_FILE="/home/abdul/fabriclab/fabric-samples/test-network/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt"
export ORG1_TLS="/home/abdul/fabriclab/fabric-samples/test-network/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt"
export ORG2_TLS="/home/abdul/fabriclab/fabric-samples/test-network/organizations/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt"
export ORDERER_CA=$(find "/home/abdul/fabriclab/fabric-samples/test-network/organizations/ordererOrganizations" -type f \( -name "*.pem" -o -name "*.crt" \) | grep -E "tlscacerts|ca\.crt" | head -n 1)
echo "Active identity: Org1MSP (peer0.org1:7051)"
EOF

cat << 'EOF' > /home/abdul/fabriclab/fabric-samples/test-network/env_org2.sh
export PATH="/home/abdul/fabriclab/fabric-samples/bin:$PATH"
export FABRIC_CFG_PATH="/home/abdul/fabriclab/fabric-samples/config"
export CORE_PEER_TLS_ENABLED=true
export CORE_PEER_LOCALMSPID="Org2MSP"
export CORE_PEER_ADDRESS="localhost:9051"
export CORE_PEER_MSPCONFIGPATH="/home/abdul/fabriclab/fabric-samples/test-network/organizations/peerOrganizations/org2.example.com/users/Admin@org2.example.com/msp"
export CORE_PEER_TLS_ROOTCERT_FILE="/home/abdul/fabriclab/fabric-samples/test-network/organizations/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt"
export ORG1_TLS="/home/abdul/fabriclab/fabric-samples/test-network/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt"
export ORG2_TLS="/home/abdul/fabriclab/fabric-samples/test-network/organizations/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt"
export ORDERER_CA=$(find "/home/abdul/fabriclab/fabric-samples/test-network/organizations/ordererOrganizations" -type f \( -name "*.pem" -o -name "*.crt" \) | grep -E "tlscacerts|ca\.crt" | head -n 1)
echo "Active identity: Org2MSP (peer0.org2:9051)"
EOF
```

Load `Org1MSP`, verify `ORDERER_CA` resolves to an existing file, and define a `cc_invoke` helper function that pauses briefly after each invoke so blocks commit before the next transaction:

```sh
source /home/abdul/fabriclab/fabric-samples/test-network/env_org1.sh
test -f "$ORDERER_CA" && echo "CA OK: $ORDERER_CA"

cc_invoke() {
  local args_json="$1"
  peer chaincode invoke \
    -o localhost:7050 \
    --ordererTLSHostnameOverride orderer.example.com \
    --tls \
    --cafile "$ORDERER_CA" \
    -C supplychain \
    -n supplychaincc \
    --peerAddresses localhost:7051 \
    --tlsRootCertFiles "$ORG1_TLS" \
    --peerAddresses localhost:9051 \
    --tlsRootCertFiles "$ORG2_TLS" \
    -c "$args_json"
  sleep 2
}
```

### 1\. Register a Batch and Initiate Transfer (`Org1MSP`)

```sh
cc_invoke '{"function":"RegisterBatch","Args":["BATCH101","MEDSKU01","300","Org1MSP"]}'
cc_invoke '{"function":"InitiateTransfer","Args":["BATCH101","Org2MSP","300"]}'
```

### 2\. Confirm Handoff (`Org2MSP`)

```sh
source /home/abdul/fabriclab/fabric-samples/test-network/env_org2.sh
cc_invoke '{"function":"ConfirmTransfer","Args":["BATCH101","Org2MSP"]}'
```

### 3\. Recall Batch, Inspect Recalled Batches, and View Clean Audit History

```sh
cc_invoke '{"function":"RecallBatch","Args":["BATCH101","Temperature deviation recorded"]}'
peer chaincode query -C supplychain -n supplychaincc -c '{"function":"GetRecalledBatches","Args":[]}' | jq .
peer chaincode query -C supplychain -n supplychaincc -c '{"function":"GetBatchHistory","Args":["BATCH101"]}' | jq .
peer chaincode query -C supplychain -n supplychaincc -c '{"function":"GetBatchHistory","Args":["BATCH101"]}' | jq -r 'reverse[] | "\(.timestamp) | \(.value.status) | Holder: \(.value.currentHolder) | Qty: \(.value.quantity) | Tx: \(.txId[0:10])..."'
```

### Verification — Step 6

Confirm `BATCH101` reflects `RECALLED` status with `Org2MSP` as `currentHolder` and that attempting a transfer on a recalled batch is rejected:

```sh
peer chaincode query -C supplychain -n supplychaincc -c '{"function":"ReadBatch","Args":["BATCH101"]}' | jq .
peer chaincode invoke -o localhost:7050 --ordererTLSHostnameOverride orderer.example.com --tls --cafile "$ORDERER_CA" -C supplychain -n supplychaincc --peerAddresses localhost:7051 --tlsRootCertFiles "$ORG1_TLS" --peerAddresses localhost:9051 --tlsRootCertFiles "$ORG2_TLS" -c '{"function":"InitiateTransfer","Args":["BATCH101","Org2MSP","100"]}'
```

**Expected `ReadBatch` JSON Output:**

```json
{
  "batchId": "BATCH101",
  "sku": "MEDSKU01",
  "quantity": 300,
  "currentHolder": "Org2MSP",
  "pendingReceiver": "",
  "pendingQuantity": 0,
  "status": "RECALLED",
  "recallReason": "Temperature deviation recorded",
  "updatedAt": "2026-12-14T12:05:05Z"
}
```

**Expected Blocked Transfer Error:**

```
Error: endorsement failure during invoke. response: status:500 message:"batch BATCH101 is RECALLED; further dispatch is blocked"
```

## Step 7: Tear Down the Network and Shut Down Cleanly

When you finish demonstrating or practicing your practical exam, shut down the Hyperledger Fabric network, remove leftover chaincode containers/images, and close WSL cleanly.

### 1\. Stop Fabric Network, Containers, and Volumes (`UbuntuSupplyChain`)

Run inside your `abdul` Ubuntu shell:

```sh
cd /home/abdul/fabriclab/fabric-samples/test-network
./network.sh down
rm -f env_org1.sh env_org2.sh supplychaincc.tar.gz
docker ps -a
docker volume prune -f
```

*(Optional)* Remove built chaincode Docker images so the next run rebuilds fresh:

```sh
docker rmi $(docker images -q "dev-peer*") 2>/dev/null || true
```

### 2\. Exit Ubuntu and Shut Down WSL 2 (`Windows PowerShell`)

Type `exit` in Ubuntu to return to Windows PowerShell, then shut down WSL 2:

```sh
exit
```

In **Windows PowerShell**:

```powershell
wsl --shutdown
wsl --list --verbose
```

&nbsp;

*(Optional — Complete Reset)* If you ever want to delete the entire `UbuntuSupplyChain` WSL profile and start completely from scratch at Step 1:

```powershell
wsl --unregister UbuntuSupplyChain
```

&nbsp;

### Verification — Step 7

Confirm no Fabric containers remain running (`docker ps -a` shows empty) and `wsl --list --verbose` reports `Stopped` under **STATE**.