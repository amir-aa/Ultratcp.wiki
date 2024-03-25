UltraTCP has 2 main modules:<br />
1. TCP server _tcpserver.py<br />
2. Web application (Flask app) _app.py<br />
these two run separately, however you can aggregate them using supervisord or even multiprocessing if you have a unix based platform.<br />
the main configurations are defined in **configs.ini** the variables in this file are:<br />
port (binding port)<br />
bindaddress (binding address)<br />
backlog (TCP backlog)<br />
buffer (Buffer size / Max Chunk size in Bytes)<br />
filespath (path to store files)<br />
dbname (SQLITE Database name)<br />
queuelen (Max Length for queue on each connection_ not limited on memory and queue object but it is a threshold, if exceeded queue will be flushed)<br />
onefile (create only one file on automatic file writing or flushing queue to file. if the value is no UltraTCP creates file for each chunk of data)<br />
appaddress (web application address)<br />
forwardto (destination for forward action)<br />

Everything in UltraTCP is occurred in 3 steps:
1. Accepting connection & start receiving data
2. Deciding what to do with received data
3. Execute action