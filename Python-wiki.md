# Python Resource Links
* Style guide for python coding: https://www.python.org/dev/peps/pep-0008/#imports
* Pylint: https://pylint.readthedocs.io/en/latest/intro.html

## How do I create a pylintrc file
rc file can be created in any of the following locations based on requirement:

* /etc/pylintrc for default global configuration
* ~/.pylintrc for default user configuration
* <your project>/pylintrc for default project configuration (used when you'll run pylint <your project>)

$ pylint --generate-rcfile > ~/.pylintrc

# Connecting to different DB
You can connect to any database, from python script, using the '''pyodbc''' module and any standard ODBC or JDBC or JTDS driver. Python pyodbc module is available for most Linux distribution. The following steps works on Ubuntu 18.04:

 sudo apt install python3-pip
 sudo apt install unixodbc-dev
 pip3 install pyodbc

{{Note| pip is a package-management system used to install and manage software packages written in Python. Use '''python3-pip''' for Python 3.x and '''pip''' for Python 2.x}}

## Connect to MS SQL
Microsoft provides a ODBC driver to connect to MS SQL Server. Following are the steps to install Microsoft ODBC Driver 17 for SQL Server in Ubuntu 18.04:

1. Add key as super user:
 sudo su 
 curl https://packages.microsoft.com/keys/microsoft.asc | apt-key add -
2. Download appropriate package for the OS version (Ubuntu 18.04):
 curl https://packages.microsoft.com/config/ubuntu/18.04/prod.list > /etc/apt/sources.list.d/mssql-release.list
3. Install the packages:
 exit
 sudo apt-get update
 sudo ACCEPT_EULA=Y apt-get install msodbcsql17
4. Optional for '''bcp''' and '''sqlcmd'''
 sudo ACCEPT_EULA=Y apt-get install mssql-tools
 echo 'export PATH="$PATH:/opt/mssql-tools/bin"' >> ~/.bash_profile
 echo 'export PATH="$PATH:/opt/mssql-tools/bin"' >> ~/.bashrc
 source ~/.bashrc
5. Check the .ini files:
 odbcinst -j
the output should be similar to the following:

<pre style="color: silver; background: black;">
unixODBC 2.3.7
DRIVERS............: /etc/odbcinst.ini
SYSTEM DATA SOURCES: /etc/odbc.ini
FILE DATA SOURCES..: /etc/ODBCDataSources
USER DATA SOURCES..: /home/xxx/.odbc.ini
SQLULEN Size.......: 8
SQLLEN Size........: 8
SQLSETPOSIROW Size.: 8
</pre>
6. Check the connection to the server from terminal using '''sqlcmd''':
 sqlcmd -S <servername/ip>,<port number> -d <dbname>-U <username> -P <password> -i <test.sql>

### Connection issue
I had issue with the port number and the connection string. If you get the following error message from '''sqlcmd'''  
<pre style="color: silver; background: black;">
Sqlcmd: Error: Microsoft ODBC Driver 17 for SQL Server : Login timeout expired.
Sqlcmd: Error: Microsoft ODBC Driver 17 for SQL Server : TCP Provider: Error code 0x2749.
Sqlcmd: Error: Microsoft ODBC Driver 17 for SQL Server : A network-related or instance-specific error has occurred while establishing a connection to SQL Server. 
Server is not found or not accessible. Check if instance name is correct and if SQL Server is configured to allow remote connections. 
For more information see SQL Server Books Online.
</pre>
or
<pre style="color: silver; background: black;">
pyodbc.OperationalError: ('HYT00', '[HYT00] [Microsoft][ODBC Driver 17 for SQL Server]Login timeout expired (0) (SQLDriverConnect)')
</pre>
These links may help:
* Diagnose the problem https://github.com/Microsoft/msphpsql/issues/190
* Identify SQL Server TCP IP port being used https://www.mssqltips.com/sqlservertip/2495/identify-sql-server-tcp-ip-port-being-used/

## An example of Python script connection
<pre>
import pyodbc

server = 'db_instance_name,port_number'
driver = '{ODBC Driver 17 for SQL Server}'
database = 'blabla'
username = '*****'
password = '*****'

connect_string = ('DRIVER=' + driver +
                  ';SERVER=' + server +
                  ';DATABASE=' + database +
                  ';UID=' + username +
                  ';PWD=' + password)

connection = pyodbc.connect(connect_string)
cursor = connection.cursor()
cursor.execute('SELECT * FROM dbo.pass_types')

for row in cursor:
    print('row = %r' % (row,))
</pre>

## Dictionary Key Handling:
If you are merging two dictionaries with same key, the later will over write the values in the first one. 
Lets say we have a ={(1,x),(2,y),(3,z)} and b = {(1,m),(4,n),(5,p)}   
Following merging will have issues:
* a.update(b) will result in a =  {(1,m),(2,y),(3,z),(4,n),(5,p)}
* c= {**a,**b} = {(1,m),(2,y),(3,z),(4,n),(5,p)}

If you are adding items with same key in a dictionary the later item will over write the previous ones.