You need to preprocess the files you want to analyze before you load them via RMA
___
If you are working directly on the server:
	
1. Open a terminal in the Websphere Application Server log directory (containing the SystemOut.log files)
2. For preprocessing the log files in the directory use the following command
		
		grep -H "PMR0003I" SystemOut*.log > outputfile.txt
		
If you are working NOT working directly on the server (e.g. only have the SystemOut.log files)
1. Create a directory containing the log files you want to analyze
2. Move all SystemOut.log files you want to analyze to the directory
3. For preprocessing the log files in the directory use the following command
		
		grep -H "PMR0003I" SystemOut*.log > outputfile.txt
		
	
