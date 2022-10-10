连接数据库
import pandas as pd
import pymysql

sql = 'select * from ***'
mysql_conn = pymysql.connect(host='10.28.****', port=3306, user='***', password='***', db='***')
task_progress = pd.read_sql(sql, mysql_conn)
task_progress