连接数据库
import pandas as pd
import pymysql

sql = 'select * from ***'
mysql_conn = pymysql.connect(host='10.28.****', port=3306, user='***', password='***', db='***')
task_progress = pd.read_sql(sql, mysql_conn)
task_progress


基于多个条件获取数据
info_plan=info[(info.loc[:,'status_merge']=='任务创建成功')&(info.loc[:,'is_deleted']==0)]

# 修改index drop表示原始列是否删除
info_set_index=info.set_index('planned_compilation_time',drop=False)

# 将某个列设置为时间序列
info.index=pd.to_datetime(info.index)

# 查看某一列是否有重复值
info.version_no.duplicated().any()