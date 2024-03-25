UltraTCP has 2 main modules:
1. TCP server _tcpserver.py
2. Web application (Flask app) _app.py
these two run separately, however you can aggregate them using supervisord or even multiprocessing if you have a unix based platform.
the main configurations are defined in **configs.ini** the variables in this file are:
port (binding port)
bindaddress (binding address)
backlog (TCP backlog)
buffer (Buffer size / Max Chunk size in Bytes)
filespath (path to store files)
dbname (SQLITE Database name)
queuelen (Max Length for queue on each connection_ not limited on memory and queue object but it is a threshold, if exceeded queue will be flushed)
onefile (create only one file on automatic file writing or flushing queue to file. if the value is no UltraTCP creates file for each chunk of data)
appaddress (web application address)
forwardto (destination for forward action)