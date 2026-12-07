# SDS Recordings with B-U585I-IOT02A Board

## Overview
This folder contains SDS recordings captured with the **B-U585I-IOT02A** board.  
The recordings include microphone (audio in) data as well as machine learning (ML) inference results.
Metadata files describe the format and usage of these recordings.

## File description
- **ML_In.n.sds** – streams of microphone data used as input for ML.  
- **ML_Out.n.sds** – streams of ML inference results.  
- **ML_In.sds.yml** – metadata description for all `ML_In.n.sds` files.  
- **ML_Out.sds.yml** – metadata description for all `ML_Out.n.sds` files.  

### Available Recordings

`ML_In.0.sds` file contains approximately **9 seconds** of microphone data (with 2 **helloworld**).  
`ML_Out.0.sds` file contains approximately **9 seconds** of ML inference results.

## Visualization of SDS recordings

Open [Arm SDS for VS Code](https://marketplace.visualstudio.com/items?itemName=Arm.cmsis-sds) and select
respective `.sds` file to view it.

![Visualization of ML data in Arm SDS VS Code extension](ArmSDS_View.png)
