# Samples with SAP RPT OSS

Used in the session "Tabular AI: In-Context Learning for Structured Business Data" at https://ml.dssconf.pl/. Contact https://profile.sap.com/u/Vitaliy-R if you have any questions.

Prerequisites
* Access to [SAP-RPT-1 Playground](https://rpt.cloud.sap/dashboard) and [SAP-RPT-1 OSS model](https://huggingface.co/SAP/sap-rpt-1-oss)
* When running in SAP Business Application Studio as per https://pytorch.org/get-started/locally/:
```shell
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install 'pandas<3' 'matplotlib'
pip install git+https://github.com/SAP-samples/sap-rpt-1-oss
```
or simply
```shell
pip install --require-venv -r requirements.txt
```
...but then you need to update the version of the CPU-only `torch` manually.
