How to enable collection of metrics 

1. Open Admin Console of Websphere Application Server
2. In the navigation tree, expand "Monitoring and Tuning"
3. Click Request Metrics
4. Enable RM by checking the "Prepare servers for request metrics collection" checkbox
5. Specify the Components RM data should be gathered for ("Components to be instrumented": None, All, Custom)
6. Select "Debug" in the "Trace level" field
7. In the "Request metrics Destination" section, check "Standard Logs" (RM records will be written to the SystemOut.log file)