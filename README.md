# IoTComparisonDataset
Evaluating sustainable IoT: Dataset resulting from the comparison of Protocol and Data Format Combinations in a PV setting
Dataset resulting from the comparison of Protocol and Data Format Combinations in a PV setting

This folder contains the raw datasets, Wireshark capture files and results for the paper "Evaluating Sustainable IoT: Recommendations for lower-impact IoT system communication". The aim of the paper was to compare various combinations of four data exchange formats (JSON, Avro, Protobuf, CSV) and three application layer protocols (HTTP, CoAP, MQTT) in terms of overhead in the context of an realistic PV IoT application.

## Setup

The original photovoltaic (PV) data is from the SolarTechLab dataset (https://www.kaggle.com/datasets/mexwell/photovoltaic-power-and-weather-parameters). For the given use case, three variants of this dataset were created. The normal version is the exact same dataset as available in Kaggle, while the short version contains only a subset of the available columns and the long version contains most columns multiple times to create a larger dataset. Those three variants of the dataset were converted into JSON, Avro, and Protobuf formats and then transferred from one machine to another using the three selected protocols: HTTP1, CoAP, and MQTT with Quality of Service (QoS) 0.

![workflow](Workflow.png "Workflow")

The figure above describes the experimental setup. The sender reads the dataset in JSON, Avro or Protobuf format from a file and sends it. The sender machine is connected by an Ethernet cable with the receiver machine, which waits for the message. Since MQTT follows a publish/ subscribe messaging model, a message broker is required, which is run inside a Docker container. The communication traffic between the two devices is captured using Wireshark (v4.4.9). All resulting capture files are analyzed using Pyshark (v0.6) with Python (v3.11.7). For each protocol and each layer, a Python script determines how many bytes are captured, how many bytes constitute the raw payload, and how many bytes are overhead. This makes it possible to measure how much overhead each protocol adds to the raw payload.

## Data Description

**captures**: Communication between the sender and receiver was recorded on the sender side using Wireshark. For each protocol and format combination and use case, there is a Wireshark capture in pcapng format.

**datasets**: This folder contains three variants of the SolarTechLab dataset in all Protobuf, CSV, Avro and JSON format. The normal version is the exact same dataset as available in Kaggle, while the short version contains only a subset of the available columns and the long version contains most columns multiple times to create a larger dataset.

**results**: The results of the analyzed Wireshark files are stored in this folder. For each protocol and format combination and use case, there are two files: a \_results file and an \_overhead file.

The \_results file contains the following columns:

- "Name" (string): Name of the protocol. The following protocols were examined: AMQP, COAP, HTTP1, HTTP2, HTTP3, MQTT QoS 0, 1, and 2, RMI, SMPP, SMTP, STOMP, WebSocket (WS), and XMPP, as well as their respective secure variants (with an additional TLS or DTLS layer).
- "Case" (string): The name of the use case. Data packets of sizes 10 bytes, 100 bytes, 10,000 bytes, and 10,000 bytes were sent.
- "Layer" (string): The network layer according to the TCP/IP model on which the data was measured. Ethernet and IP (IPv4) were defined as the network access layer and Internet layer, respectively. The transport and application layers vary depending on which protocol is currently being analyzed.
- "NumberOfPackets" (integer): The number of recorded packets.
- "TotalSize" (integer): The total number of bytes in all recorded packets.
- "DataPacketsSize" (integer): The number of bytes in the data packets.
- "LayerSize" (integer): The number of bytes in the respective layer.
- "ControlPacketsSize" (integer): The number of bytes measured for non-data packets, such as packets used to establish and terminate connections.
- "RequiredHeader" (integer): The number of bytes reserved for the protocol's mandatory header.
- "OptionalHeader" (integer): The number of bytes reserved for the protocol's optional header.
- "OtherOverhead" (integer): The number of bytes that cannot be assigned to either the data or the mandatory and optional headers.
- "PayloadSize" (integer): The number of bytes in which the data has been packaged as the protocol's payload field. This includes the syntax or the respective protocol-specific format in which the payload is stored.
- "DataSize" (integer): The number of bytes in the raw data for the respective use case.

The \_overhead file contains the following columns:

- "Name", ‘Case’, and "Layer" (string): see the description of \_sum.
- "OverheadOfLayer" (float): What percentage of the layer consists of protocol overhead
- "LayerOverhead" (float): What percentage of the total data volume (payload + overhead) is accounted for by this layer’s overhead?
- "OverheadRatio" (float): What percentage of the total data traffic is accounted for by overhead?
- "OverheadNonData" (float): What percentage of the total data traffic consists of non-data packets?

## Related Publication
If you use this dataset, please cite the following publication:

```bibtex
@INPROCEEDINGS{iot_comp_2026,
title = {Evaluating Sustainable IoT: Recommendations for Efficient IoT System Communication},
journal = {Internet of Things},
pages = {102176},
year = {2026},
issn = {2542-6605},
doi = {https://doi.org/10.1016/j.iot.2026.102176},
}
```  


## Funding
This work was supported by:

Interreg ABH: From 04/2023 to 03/2027, the IoT Sustainability Lab is funded by the Interreg VI ”Alpenrhein-Bodensee-Hochrhein programme” with resources provided by the European Regional Development Fund (ERDF) and the Swiss Confederation.
Interreg BayAT: The project ”AI4GREEN: Data Science for Sustainability” takes place under the funding code BA0100172 as part of the INTERREG programme ”Bayern-Austria” 2021-2027 with cofinancing from the European Union.

## Contributors
Bianca Kasper (Research Centre Business Informatics, Vorarlberg University of Applied Sciences)
René Pawlitzek (Institute for Electronics, Sensors and Actuators, Eastern Switzerland University of Applied Sciences)
Michael Hellwig (Research Centre Business Informatics, Vorarlberg University of Applied Sciences)
