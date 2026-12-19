# Open5G-Monitor
Authors: CHAKER Zakaria,
         LECONTE Yohan,
         NSANGUE Nathan,
         ROIG Lucas.
Date: Dec. 2026

## Overview
A 5G Network Performance Monitoring platform based on Open5GS and OCUDU gNB.

## Projet: Standards-Based-Monitoring
Design an efficient, standards-compliant way for the startup to collect monitoring data from 5G network functions, reusing Sylva's observability stack where it fits. Collect counters from Open5GS, which already names its Prometheus metrics after 3GPP TS 28.552 (e.g. `fivegs_amffunction_rm_reginitreq`), and from an OCUDU gNB. Deliver the same counters four ways: 
- Prometheus scraping
- 3GPP file-based reporting (XML file plus `notifyFileReady`)
- VES `stndDefined` events to a VES collector
- 3GPP streaming over WebSocket (TS 28.532)
Store them in a Prometheus/Thanos backend. Measure bandwidth, CPU, delay and integration effort as the counter count grows tenfold per step, then recommend one design and deliver a reference implementation.

## Design 
![Open5G-Monitor Architecture](docs/Open5GS-Monitor-Design.png)

## Transport Methods
The goal is to develop a tool capable of executing 4 different transport methods from the same normalized counters:

- Prometheus Scraping: The adapter exposes an HTTP endpoint (/metrics). Prometheus scrapes this endpoint at a regular interval (every n seconds) to collect and store the metrics.

- 3GPP File-Based (XML): The adapter periodically writes an XML file aggregating the counters for a given time window, then sends a notifyFileReady notification. The collector then downloads the file, parses it, and re-exports the metrics to Prometheus.

- VES (stndDefined): The normalized counters are encapsulated in a JSON message using the VES stndDefined format. The adapter (VES stndDefined Adapter) then sends this event via an HTTP POST request to the VES Collector.

- WebSocket (3GPP TS 28.532): A persistent TCP connection is opened between the adapter and the WebSocket consumer, allowing metrics to be pushed continuously with low latency and without per-request HTTP header overhead.
