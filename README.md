# Factory Sim SAP S-4HANA Package

**Part 2 of 2: the Fuuz package.** It installs into your Fuuz tenant and connects it to the **SAP S/4HANA**
simulator (`sap-s4hana`), which is [Part 1, Factory Sim SAP S/4HANA](https://marketplace.fuuz.com/apps/factory-sim-sap-s4hana) and runs in Docker on your own computer.

On-premise S/4HANA over SAP Gateway: the released API_* OData services, with embedded EWM. Push and pull orders and confirmations with S/4HANA. Bootcamp courses 3 and 11.

The package adds 1 device and 24 data flows to your tenant, bound to the device gateway the
[Factory Simulation Suite](https://marketplace.fuuz.com/apps/factory-simulation-suite) installs and pairs as `sims-gateway`.

## Install

1. Install the Factory Simulation Suite once ([how](https://github.com/Fuuz-Deployment/factory-simulation-suite#install)): its installer for Windows, macOS or Linux sets up
   Docker, the launch panel and the shared Fuuz device gateway.
2. Install the simulator, [Factory Sim SAP S/4HANA](https://marketplace.fuuz.com/apps/factory-sim-sap-s4hana): in the launch panel at http://localhost:7990 click
   **Install** on it, or pick it in the installer's list.
3. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
4. Install this package into the same tenant from the Fuuz Marketplace, or import
   [Plant Sim SAP S-4HANA@0.1.0.fuuz](Plant%20Sim%20SAP%20S-4HANA@0.1.0.fuuz) from this repo.
5. Run its flows from **Data Flows** (its sample suite checks every call), or call them from your own flows, screens or the API. The simulator's own page (from the launch panel) walks
   through the same steps under **Connect to Fuuz**.

## What's inside

- Devices: sims: SAP S/4HANA S4H/100 (OData V2, HTTP Client)
- Data flows: simsSapS4Get, simsSapS4OrderList, simsSapS4OrderDetail, simsSapS4Stock, simsSapS4Confirm, simsSapS4GoodsMovement, simsSapS4WarehouseTaskCreate, simsSapS4WarehouseTaskConfirm, simsSapS4PostGoodsIssue, simsSapS4SampleP01OrderList, simsSapS4SampleP02OrderDetail, simsSapS4SampleP03Product, simsSapS4SampleP04Stock, simsSapS4SampleP05Confirm, simsSapS4SampleP06TransferPosting, simsSapS4SampleP07WarehouseTask, simsSapS4SampleN01OrderNotFound, simsSapS4SampleN02ConfirmNotReleased, simsSapS4SampleN03Deficit, simsSapS4SampleN04EwmStorageLocation, simsSapS4SampleN05TaskBlockedBin, simsSapS4SampleN06ConfirmUnknownTask, simsSapS4SampleN07GoodsIssueNotPicked, simsSapS4SampleSuite

Version 0.1.0. Built in [fuuz-plant-sim](https://github.com/Fuuz-Deployment/fuuz-plant-sim). For development, demos
and training, not for production use.
