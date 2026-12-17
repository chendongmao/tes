-- pems.t_eplatform_incident definition

-- Drop table

-- DROP TABLE pems.t_eplatform_incident;

CREATE TABLE pems.t_eplatform_incident (
	id int8 NOT NULL, -- 主键
	auto_id int8 NOT NULL, -- 事件編號
	incident_title varchar(500) NULL DEFAULT NULL::character varying, -- 標題
	status varchar(20) NULL DEFAULT NULL::character varying, -- 狀態 “Active”, “Inactive”
	start_date date NULL, -- 開始日期
	completion_date date NULL, -- 完結日期
	remark varchar(1000) NULL DEFAULT NULL::character varying, -- 備注
	updated_date timestamp NULL, -- 更新日期
	created_date timestamp NULL, -- 創建日期
	data_source varchar(20) NOT NULL, -- 来源业务库（HKI、K、NTE、NTW）
	CONSTRAINT t_eplatform_incident_pkey PRIMARY KEY (id),
	CONSTRAINT uk_auto_id_datasource_incident UNIQUE (auto_id,data_source)
)
WITH (
	orientation=row,
	compression=no,
	storage_type=USTORE,
	segment=off
);

-- Column comments

COMMENT ON COLUMN pems.t_eplatform_incident.id IS '主键';
COMMENT ON COLUMN pems.t_eplatform_incident.auto_id IS '事件編號';
COMMENT ON COLUMN pems.t_eplatform_incident.incident_title IS '標題';
COMMENT ON COLUMN pems.t_eplatform_incident.status IS '狀態 “Active”, “Inactive”';
COMMENT ON COLUMN pems.t_eplatform_incident.start_date IS '開始日期';
COMMENT ON COLUMN pems.t_eplatform_incident.completion_date IS '完結日期';
COMMENT ON COLUMN pems.t_eplatform_incident.remark IS '備注';
COMMENT ON COLUMN pems.t_eplatform_incident.updated_date IS '更新日期';
COMMENT ON COLUMN pems.t_eplatform_incident.created_date IS '創建日期';
COMMENT ON COLUMN pems.t_eplatform_incident.data_source IS '来源业务库（HKI、K、NTE、NTW）';

-- Permissions;


-- pems.t_eplatform_estate definition

-- Drop table

-- DROP TABLE pems.t_eplatform_estate;

CREATE TABLE pems.t_eplatform_estate (
	id int8 NOT NULL, -- 主键
	auto_id int8 NOT NULL, -- 地區/屋苑編號
	incident_id int8 NULL, -- 事件編號
	region varchar(50) NULL DEFAULT NULL::character varying, -- 地區
	estate varchar(500) NULL DEFAULT NULL::character varying, -- 屋苑
	remark varchar(1000) NULL DEFAULT NULL::character varying, -- 備注
	updated_date timestamp NULL, -- 更新日期
	created_date timestamp NULL, -- 創建日期
	data_source varchar(20) NOT NULL, -- 来源业务库（HKI、K、NTE、NTW）
	CONSTRAINT t_eplatform_estate_pkey PRIMARY KEY (id),
	CONSTRAINT uk_auto_id_datasource_estate UNIQUE (auto_id, data_source) WITH (storage_type=USTORE) BY GLOBAL INDEX
)
WITH (
	orientation=row,
	compression=no,
	storage_type=USTORE,
	segment=off
);

-- Column comments

COMMENT ON COLUMN pems.t_eplatform_estate.id IS '主键';
COMMENT ON COLUMN pems.t_eplatform_estate.auto_id IS '地區/屋苑編號';
COMMENT ON COLUMN pems.t_eplatform_estate.incident_id IS '事件編號';
COMMENT ON COLUMN pems.t_eplatform_estate.region IS '地區';
COMMENT ON COLUMN pems.t_eplatform_estate.estate IS '屋苑';
COMMENT ON COLUMN pems.t_eplatform_estate.remark IS '備注';
COMMENT ON COLUMN pems.t_eplatform_estate.updated_date IS '更新日期';
COMMENT ON COLUMN pems.t_eplatform_estate.created_date IS '創建日期';
COMMENT ON COLUMN pems.t_eplatform_estate.data_source IS '来源业务库（HKI、K、NTE、NTW）';

-- Permissions

GRANT SELECT ON TABLE pems.t_eplatform_estate TO coss;
GRANT ALL ON TABLE pems.t_eplatform_estate TO pems;


-- pems.t_eplatform_building definition

-- Drop table

-- DROP TABLE pems.t_eplatform_building;

CREATE TABLE pems.t_eplatform_building (
	id int8 NOT NULL, -- 主键
	auto_id int8 NOT NULL, -- 樓宇/單位 編號
	region_estate_id int8 NULL, -- 地區/屋苑 編號
	block varchar(250) NULL DEFAULT NULL::character varying, -- 座
	building_name varchar(500) NULL DEFAULT NULL::character varying, -- 樓宇
	floor varchar(50) NULL DEFAULT NULL::character varying, -- 層數
	flat varchar(50) NULL DEFAULT NULL::character varying, -- 單位/室
	vip varchar(50) NULL DEFAULT NULL::character varying, -- VIP
	referral varchar(50) NULL DEFAULT NULL::character varying, -- 信息來源
	remark varchar(1000) NULL DEFAULT NULL::character varying, -- 備注
	updated_date timestamp NULL, -- 更新日期
	created_date timestamp NULL, -- 創建日期
	data_source varchar(20) NOT NULL, -- 来源业务库（HKI、K、NTE、NTW）
	CONSTRAINT t_eplatform_building_pkey PRIMARY KEY (id),
	CONSTRAINT uk_auto_id_datasource_building UNIQUE (auto_id, data_source) WITH (storage_type=USTORE) BY GLOBAL INDEX
)
WITH (
	orientation=row,
	compression=no,
	storage_type=USTORE,
	segment=off
);

-- Column comments

COMMENT ON COLUMN pems.t_eplatform_building.id IS '主键';
COMMENT ON COLUMN pems.t_eplatform_building.auto_id IS '樓宇/單位 編號';
COMMENT ON COLUMN pems.t_eplatform_building.region_estate_id IS '地區/屋苑 編號';
COMMENT ON COLUMN pems.t_eplatform_building.block IS '座';
COMMENT ON COLUMN pems.t_eplatform_building.building_name IS '樓宇';
COMMENT ON COLUMN pems.t_eplatform_building.floor IS '層數';
COMMENT ON COLUMN pems.t_eplatform_building.flat IS '單位/室';
COMMENT ON COLUMN pems.t_eplatform_building.vip IS 'VIP';
COMMENT ON COLUMN pems.t_eplatform_building.referral IS '信息來源';
COMMENT ON COLUMN pems.t_eplatform_building.remark IS '備注';
COMMENT ON COLUMN pems.t_eplatform_building.updated_date IS '更新日期';
COMMENT ON COLUMN pems.t_eplatform_building.created_date IS '創建日期';
COMMENT ON COLUMN pems.t_eplatform_building.data_source IS '来源业务库（HKI、K、NTE、NTW）';

-- Permissions

GRANT SELECT ON TABLE pems.t_eplatform_building TO coss;
GRANT ALL ON TABLE pems.t_eplatform_building TO pems;


-- pems.t_eplatform_customer definition

-- Drop table

-- DROP TABLE pems.t_eplatform_customer;

CREATE TABLE pems.t_eplatform_customer (
	id int8 NOT NULL, -- 主键
	auto_id int8 NOT NULL, -- Case編號
	building_unit_id int8 NULL, -- 樓宇/單位編號
	contact_name varchar(250) NULL DEFAULT NULL::character varying, -- 聯絡名稱
	contact_number varchar(250) NULL DEFAULT NULL::character varying, -- 聯絡號碼
	remark varchar(1000) NULL DEFAULT NULL::character varying, -- 備注
	updated_date timestamp NULL, -- 更新日期
	created_date timestamp NULL, -- 創建日期
	data_source varchar(20) NOT NULL, -- 来源业务库（HKI、K、NTE、NTW）
	CONSTRAINT t_eplatform_customer_pkey PRIMARY KEY (id),
	CONSTRAINT uk_auto_id_datasource_cus UNIQUE (auto_id, data_source) WITH (storage_type=USTORE) BY GLOBAL INDEX
)
WITH (
	orientation=row,
	compression=no,
	storage_type=USTORE,
	segment=off
);

-- Column comments

COMMENT ON COLUMN pems.t_eplatform_customer.id IS '主键';
COMMENT ON COLUMN pems.t_eplatform_customer.auto_id IS 'Case編號';
COMMENT ON COLUMN pems.t_eplatform_customer.building_unit_id IS '樓宇/單位編號';
COMMENT ON COLUMN pems.t_eplatform_customer.contact_name IS '聯絡名稱';
COMMENT ON COLUMN pems.t_eplatform_customer.contact_number IS '聯絡號碼';
COMMENT ON COLUMN pems.t_eplatform_customer.remark IS '備注';
COMMENT ON COLUMN pems.t_eplatform_customer.updated_date IS '更新日期';
COMMENT ON COLUMN pems.t_eplatform_customer.created_date IS '創建日期';
COMMENT ON COLUMN pems.t_eplatform_customer.data_source IS '来源业务库（HKI、K、NTE、NTW）';

-- Permissions

GRANT SELECT ON TABLE pems.t_eplatform_customer TO coss;
GRANT ALL ON TABLE pems.t_eplatform_customer TO pems;





-- pems.t_eplatform_case definition

-- Drop table

-- DROP TABLE pems.t_eplatform_case;

CREATE TABLE pems.t_eplatform_case (
	id int8 NOT NULL, -- 主键
	auto_id int8 NULL, -- Case編號
	building_unit_id int8 NULL, -- 樓宇/單位編號
	user_post varchar(50) NULL DEFAULT NULL::character varying, -- 職位
	user_name varchar(200) NULL DEFAULT NULL::character varying, -- 用戶名稱
	date_time timestamp NULL, -- 日期時間
	status int4 NULL, -- 0=沒有匯報\n1=有待跟進\n2=部份完成\n3=第一次完成\n4=重覆個案(需要跟進)\n5=重覆個案(完成)
	cs_other_status text NULL, -- ["其他", "情況1"]
	meter_flushing int4 NULL, -- 1 =沖錶
	data_source varchar(20) NULL DEFAULT NULL::character varying, -- 来源业务库（HKI、K、NTE、NTW）
	appointment_time varchar(255) NULL DEFAULT NULL::character varying, -- 預約時間
	responsible_unit varchar(255) NULL DEFAULT NULL::character varying, -- 負責單位/人員
	responsible_contact varchar(255) NULL DEFAULT NULL::character varying, -- 負責單位/人員 聯絡
	remark varchar(255) NULL DEFAULT NULL::character varying, -- 備注
	equipment_details text NULL, -- 設備名稱及情況
	updated_date timestamp NULL, -- 更新日期
	created_date timestamp NULL, -- 创建日期
	CONSTRAINT t_eplatform_case_pkey PRIMARY KEY (id),
	CONSTRAINT uk_auto_id_datasource_case UNIQUE (auto_id,data_source)
)
WITH (
	orientation=row,
	compression=no,
	storage_type=USTORE,
	segment=off
);

-- Column comments

COMMENT ON COLUMN pems.t_eplatform_case.id IS '主键';
COMMENT ON COLUMN pems.t_eplatform_case.auto_id IS 'Case編號';
COMMENT ON COLUMN pems.t_eplatform_case.building_unit_id IS '樓宇/單位編號';
COMMENT ON COLUMN pems.t_eplatform_case.user_post IS '職位';
COMMENT ON COLUMN pems.t_eplatform_case.user_name IS '用戶名稱';
COMMENT ON COLUMN pems.t_eplatform_case.date_time IS '日期時間';
COMMENT ON COLUMN pems.t_eplatform_case.status IS '0=沒有匯報\n1=有待跟進\n2=部份完成\n3=第一次完成\n4=重覆個案(需要跟進)\n5=重覆個案(完成)';
COMMENT ON COLUMN pems.t_eplatform_case.cs_other_status IS '["其他", "情況1"]';
COMMENT ON COLUMN pems.t_eplatform_case.meter_flushing IS '1 =沖錶';
COMMENT ON COLUMN pems.t_eplatform_case.data_source IS '来源业务库（HKI、K、NTE、NTW）';
COMMENT ON COLUMN pems.t_eplatform_case.appointment_time IS '預約時間';
COMMENT ON COLUMN pems.t_eplatform_case.responsible_unit IS '負責單位/人員';
COMMENT ON COLUMN pems.t_eplatform_case.responsible_contact IS '負責單位/人員 聯絡';
COMMENT ON COLUMN pems.t_eplatform_case.remark IS '備注';
COMMENT ON COLUMN pems.t_eplatform_case.equipment_details IS '設備名稱及情況';
COMMENT ON COLUMN pems.t_eplatform_case.updated_date IS '更新日期';
COMMENT ON COLUMN pems.t_eplatform_case.created_date IS '创建日期';

-- Permissions;











账号	密码
wsd_ws_test_01	CosS@wsd.ws01
wsd_ws_test_02	CosS@wsd.ws02
wsd_ws_test_03	CosS@wsd.ws03


https://10.66.168.83/COSS/login




t_eplatform_incident
t_eplatform_estate
t_eplatform_building
t_eplatform_customer
t_eplatform_case
t_eplatform_deleted


Dear 黄经理，
    PEMS已完成接收e-platform (UAT环境)的数据。
    可使用e-platform团队提供的登录账户和密码，在e-platform系统创建事件、屋苑、楼栋、客户、个案、删除记录数据，之后可在PEMS ISIT数据库查看接收下来的数据。

    PEMS存储数据表名如下：
t_eplatform_incident
t_eplatform_estate
t_eplatform_building
t_eplatform_customer
t_eplatform_case
t_eplatform_deleted
    各表以“data_source”字段区分四分区，数据项按e-platform接口文档的数据结构存储，请查看和进行后续抽取事宜


http://10.66.92.209/WsdIncident/dashboard

Account for PEMS

Username: pemsuat

Password: pems@4321

Account for COSS.

Username: cossuat

Password: coss@4321

 




现在要抽取管网设备的监测历史数据，数据量比较大，需要分批抽取数据，每次抽取数据量在2000左右，设备的监测数据的基本信息如下所示：
1.每个设备（device）有4个传感器（sensor），即每个设备每次会有4条数据
2.设备数据采集频率为15分钟一次，每天就要采集96次，每天产生的数据量为480条
3.接口每次获取的数据量在2000条左右，所以一次调用4个设备（设备一条的监测历史数据）获取1920条数据。

接口内容：

### 获取历史数据·多设备

`POST` `/api/open/share/sensor/history/multi-device`

时间范围内的明细数据，按 deviceId 分组，游标翻页。

**请求头**

| 参数名 | 类型   | 必填 | 说明                          |
| ------ | ------ | ---- | ----------------------------- |
| AppKey | string | 是   | AppKey 公开标识（唯一鉴权头） |

**请求体字段**

| 参数名    | 类型          | 必填 | 说明                                                 |
| --------- | ------------- | ---- | ---------------------------------------------------- |
| deviceIds | array[string] | 是   | 设备 ID 集合，至少一个                               |
| sensorId  | string        | 是   | 传感器标识（= DECODE sensor_id）                     |
| startTime | string        | 是   | 起始时间 yyyy-MM-dd HH:mm:ss（含）                   |
| endTime   | string        | 是   | 结束时间 yyyy-MM-dd HH:mm:ss（含）                   |
| cursor    | string        | 否   | 游标：上一页返回的 nextCursor；空=取首页（最新一批） |
| pageSize  | int32         | 否   | 每页条数（按扁平行计，非分组数）；空=默认 500        |

**请求示例**

```json
{
  "deviceIds": [
    "string"
  ],
  "sensorId": "string",
  "startTime": "string",
  "endTime": "string",
  "cursor": "string",
  "pageSize": 0
}
```

**响应参数**

| 参数名  |            | 类型            | 说明                                                  |
| ------- | ---------- | --------------- | ----------------------------------------------------- |
| code    |            | int32           | 业务码，0=成功；非 0 见错误码表                       |
| message |            | string          | 提示信息（随请求语言本地化）                          |
| data    |            | OpenHistoryPage |                                                       |
|         | groups     | object          | 数据点分组（组内按时间倒序）                          |
|         | nextCursor | string          | 下一页游标（不透明串，原样回传）；无更多数据时为 null |
|         | hasMore    | boolean         | 是否可能还有下一页（本页取满 pageSize 即为 true）     |

**响应示例**

```json
{
  "code": 0,
  "message": "string",
  "data": {
    "groups": {},
    "nextCursor": "string",
    "hasMore": true
  }
}
```
参考代码：



输出内容要求：
1.输出ods建表语句表名称为：coss_ods.ods_cmsdms_pnw_sensor_data_hst_di
2.字段信息参考接口的返回结果
数据抽取代码：
1.代码文件名称为：ods_cmsdms_pnw_sensor_data_hst_di.py
2.代码的格式请参考《参考代码》内容，需要支持样例代码的特性
3.尽量少改动《参考代码内容》
4.代码入参情况，在默认不输入参数的情况下，默认的时间参数是前一天，如果输入时间参数的话需要按照时间参数来定 第一个参数为startTime 第二个参数为endTime
5.输出的代码需要可以 直接运行
6.生成的接口不能太危险，影响到接口服务器项目，生成完成接口后需要重新验证接口代码的合理性，并给出相关的优化建议
















# 户表地图服务建表
where ods_update_time >= '2026-11-24 15:57:40.869'
-- 水表信息
drop table if exists coss_dm.dm_ass_user_meter_di;
create table if not exists coss_dm.dm_ass_user_meter_di (
    meter_no varchar(32),
	meter_type_code varchar(32),
	meter_status varchar(32),
	region_abbr varchar(5),
	admin_division_code varchar(12),
	serial_no varchar(32),
	receive_time timestamp(6),
	retire_time timestamp(6),
	comments varchar(512),
	retire_rsn_code varchar(32),
	recond_time timestamp(6),
	premise_id varchar(32),
	amr varchar(2),
	hsic_category varchar(32),
    hsic_code varchar(32),
	coordinate_x decimal(17,10),
    coordinate_y decimal(17,10),
	dm_update_time timestamp(6) default current_timestamp,
	dm_load_time timestamp(6) default current_timestamp,
	primary key (meter_no)
)
with (orientation = row, compression = no)
distribute by hash (meter_no);
comment on table coss_dm.dm_ass_user_meter_di is 'Water meter information table';
comment on column coss_dm.dm_ass_user_meter_di.meter_no is 'Meter number';
comment on column coss_dm.dm_ass_user_meter_di.meter_type_code is 'Meter type code';
comment on column coss_dm.dm_ass_user_meter_di.meter_status is 'Meter status indicator (Active/Inactive/Retired)';
comment on column coss_dm.dm_ass_user_meter_di.region_abbr is 'Regional Abbreviation';
comment on column coss_dm.dm_ass_user_meter_di.admin_division_code is 'Administrative Division Code';
comment on column coss_dm.dm_ass_user_meter_di.serial_no is 'Serial number of the meter';
comment on column coss_dm.dm_ass_user_meter_di.receive_time is 'Receive date';
comment on column coss_dm.dm_ass_user_meter_di.retire_time is 'Retire date';
comment on column coss_dm.dm_ass_user_meter_di.comments is 'Comments';
comment on column coss_dm.dm_ass_user_meter_di.retire_rsn_code is 'Retire reason code';
comment on column coss_dm.dm_ass_user_meter_di.recond_time is 'Recondition date';
comment on column coss_dm.dm_ass_user_meter_di.premise_id is 'Premise ID';
comment on column coss_dm.dm_ass_user_meter_di.amr is 'AMR flag';
comment on column coss_dm.dm_ass_user_meter_di.hsic_category is 'Industry Classification Category'
comment on column coss_dm.dm_ass_user_meter_di.hsic_code is 'Industry Classification Code'
comment on column coss_dm.dm_ass_user_meter_di.coordinate_x is 'Coordinate X';
comment on column coss_dm.dm_ass_user_meter_di.coordinate_y is 'Coordinate Y';
comment on column coss_dm.dm_ass_user_meter_di.dm_update_time is 'Data Update Time';
comment on column coss_dm.dm_ass_user_meter_di.dm_load_time is 'Data Loading Time';


-- subject     areas: water assets areas
-- function describe: import the meter data into the table coss_dm.dm_ass_user_meter_di
-- create       date: 2026/05/18
-- modify date     modify by      modify content 
-- 
-- source table
-- coss_dwd.dwd_ass_user_meter_di                                 water meter information table
-- target table
-- coss_dm.dm_ass_user_meter_di                                   water meter information table
insert into coss_dm.dm_ass_user_meter_di(
    meter_no,                -- meter number
    meter_type_code,         -- meter type code
    region_abbr,             -- regional abbreviation
    admin_division_code,     -- administrative division code
    meter_status,            -- meter status indicator (active/inactive/retired)
    serial_no,               -- serial number of the meter
    receive_time,            -- receive date
    retire_time,             -- retire date
    comments,                -- comments
    retire_rsn_code,         -- retire reason code
    recond_time,             -- recondition date
	premise_id,              -- premise id
    amr,                     -- amr flag
    coordinate_x,            -- coordinate x
    coordinate_y             -- coordinate y
)
select
    meter_no,
	meter_type_code,
    region_abbr,
	admin_division_code,
	meter_status,
	serial_no,
	receive_time,
	retire_time,
	comments,
	retire_rsn_code,
	recond_time,
	premise_id,
	amr,
    coordinate_x,
	coordinate_y
from
    coss_dwd.dwd_ass_user_meter_di
where dwd_update_time > '${dm_update_time}'
on duplicate key 
update
    region_abbr = values(region_abbr),
	admin_division_code = values(admin_division_code),
    meter_status = values(meter_status),
	receive_time = values(receive_time),
	retire_time = values(retire_time),
	comments = values(comments),
	retire_rsn_code = values(retire_rsn_code),
	recond_time = values(recond_time),
	premise_id = values(premise_id),
	coordinate_x = values(coordinate_x),
	coordinate_y = values(coordinate_y),
	dm_update_time = current_timestamp;



	












水质事故专题
原水监测+地图
原水监测+地图
管网一张图和其他相关的页面
问Andrew？？计算智能水表屋苑用水量趋势

https://docs.qq.com/sheet/DSktWWUFnY0dWQ09v?tab=BB08J2

https://10.66.110.21:6443/arcgis/rest/services/WCDMSMAP/DISTRICT/MapServer/0


DP ip
192.168.101.238
192.168.101.138
192.168.101.145

jdbc:postgresql://192.168.130.137:8000,192.168.130.11:8000,192.168.130.213:8000,192.168.130.145:8000/wsd?autoBalance=true&refreshCNIpListTime=3







用户一张图要改为消费者（consumer）
要在地图上展示TMF水表，水表读数，和屋邨或屋苑的关系
冲厕水一张图要添加海水配水库
漏损管理分析和缓冲区分析合并
抽水站监测，要展示抽水站的压力，流量，运行状态
找holmes 讨论CMSDMS 接口对接数据问题
	

# LAB CONNECT指标数据模拟

-- 删除2026年的数据
delete  from coss_dm.dm_wtw_water_quality_verification_item_di
where 
sample_date >= '2026-01-01 00:00:00.000' --  order by sample_date desc 


-- 重新生成2026年数据
insert into coss_dm.dm_wtw_water_quality_verification_item_di
select 
verification_id
,i_code
,sample_date + interval '2year' sample_date
,verification_item_id * 100 +2 verification_item_id
,loc_id
,loc_full_name
,water_type_code
,water_type_en
,water_type_tc
,water_type_cn
,ph_manual
,turb_manual
,rcl2_manual
,fluoride_manual
,mn_manual
,nh3_manual
,uv_manual
,current_timestamp dm_update_time
,current_timestamp dm_load_time
from coss_tmp.dm_wtw_water_quality_verification_item_di_arch260927
where sample_date >= '2024-01-01 00:00:00.000' and sample_date < '2025-01-01 00:00:00.000'  
order by sample_date asc

-- 删除大于演示时间的数据
delete  from coss_dm.dm_wtw_water_quality_verification_item_di
where 
sample_date >= '2026-10-12 00:00:00.000' 








http://172.20.1.93:8081/locationMap?HKMap=false

insert into coss_dm.dm_wtw_water_quality_verification_item_di 
select 
verification_id
,i_code
,sample_date + interval '2year' sample_date
,verification_item_id * 100 +2 verification_item_id
,loc_id
,loc_full_name
,water_type_code
,water_type_en
,water_type_tc
,water_type_cn
,ph_manual
,turb_manual
,rcl2_manual
,fluoride_manual
,mn_manual
,nh3_manual
,uv_manual
,current_timestamp dm_update_time
,current_timestamp dm_load_time
from coss_tmp.dm_wtw_water_quality_verification_item_di_arch260926
where sample_date >= '2024-01-01 00:00:00.000' and sample_date < '2025-01-01 00:00:00.000'  
order by sample_date asc

insert into coss_dm.dm_wtw_water_quality_verification_item_di 
select * from 
coss_tmp.dm_wtw_water_quality_verification_item_di_arch260926








select *   from coss_dm.dm_wtw_daily_water_treatment_works_item_di 
where statistical_day >= 20260924
order by statistical_day asc 


select *  from coss_dm.dm_wtw_daily_water_treatment_works_item_di

insert into coss_dm.dm_wtw_daily_water_treatment_works_item_di 
select * from coss_tmp.dm_wtw_daily_water_treatment_works_item_di_arch260926

insert into coss_dm.dm_wtw_daily_water_treatment_works_item_di 
select 
statistical_day+10000 statistical_day
,installation_id
,inter_item_code
,item_value
,current_timestamp dm_update_time
,current_timestamp dm_load_time
from coss_tmp.dm_wtw_daily_water_treatment_works_item_di_arch260926
where statistical_day >= 20250101 and statistical_day < 20260101 





【Date Scope】: By Month:2026-04
【Water Type】: Fresh Water
【Complaint Type】: (S1)odour with solvent smell
【State】: Completed
【District】: Wan Chai
【Region】: HKI
【Location】: Causeway Centre Block C
【PEMSID】: 2605025DW2B



【Date Scope】: By Custom: 2026-04-01 0:00:00 - 2026-04-30 0:00:00









# DM

## dm_wtw_etl_tuenmun_monitoring_min(调度任务)

### dm_wtw_opc_data_rt_mini

#### create table

```sql
drop table if exists coss_dm.dm_wtw_opc_data_rt_mini;
create table if not exists coss_dm.dm_wtw_opc_data_rt_mini (
	installation_id varchar(50) not null,
	tag_name_en     varchar(128) null,
	tag_value     decimal(25,5) null,
    tag_value_avg decimal(25,5) null,
    tag_value_min decimal(25,5) null,
    tag_value_max decimal(25,5) null,
    quality  int,
	tag_time timestamp not null,
	dm_update_time timestamp(6) not null,
    dm_load_time timestamp(6) not null,
    primary key(installation_id, tag_name_en)
)
with (
	orientation=row,
	compression=no,
	storage_type=ustore,
	segment=off
);
comment on table  coss_dm.dm_wtw_opc_data_rt_mini                     is 'Water Treatment Work Tag Opc Real Time Data';
comment on column coss_dm.dm_wtw_opc_data_rt_mini.installation_id              is 'Installation ID';
comment on column coss_dm.dm_wtw_opc_data_rt_mini.tag_name_en         is 'Tag Name';
comment on column coss_dm.dm_wtw_opc_data_rt_mini.tag_value           is 'Tag Value';
comment on column coss_dm.dm_wtw_opc_data_rt_mini.tag_value_avg       is 'Tag Value Avg';
comment on column coss_dm.dm_wtw_opc_data_rt_mini.tag_value_min       is 'Tag Value Min';
comment on column coss_dm.dm_wtw_opc_data_rt_mini.tag_value_max       is 'Tag Value Max';
comment on column coss_dm.dm_wtw_opc_data_rt_mini.quality             is 'Quality';
comment on column coss_dm.dm_wtw_opc_data_rt_mini.tag_time            is 'Tag Time';
comment on column coss_dm.dm_wtw_opc_data_rt_mini.dm_update_time      is 'Update Time';
comment on column coss_dm.dm_wtw_opc_data_rt_mini.dm_load_time        is 'Load Time';

```

### dm_wtw_opc_data_hst_mini_month

#### create table

```sql
drop table if exists coss_dm.dm_wtw_opc_data_hst_mini_month;

create table if not exists coss_dm.dm_wtw_opc_data_hst_mini_month (
    installation_id          varchar(50)    not null,
    tag_name_en     varchar(128)   null,
    tag_value       decimal(25,5)  null,
    tag_value_avg   decimal(25,5)  null,
    tag_value_min   decimal(25,5)  null,
    tag_value_max   decimal(25,5)  null,
    quality         int            null,
    tag_time        timestamp      not null,
    dm_update_time  timestamp(6)      not null,
    dm_load_time    timestamp(6)   not null,
    primary key (installation_id, tag_name_en, tag_time)
)
with (
    orientation=row,
    compression=no,
    storage_type=ustore,
    segment=off
)
partition by range (tag_time) (
    -- 2025 monthly partitions
    partition mh_202501 values less than ('2025-02-01 00:00:00'),
    partition mh_202503 values less than ('2025-04-01 00:00:00'),
    partition mh_202505 values less than ('2025-06-01 00:00:00'),
    partition mh_202507 values less than ('2025-08-01 00:00:00'),
    partition mh_202509 values less than ('2025-10-01 00:00:00'),
    partition mh_202511 values less than ('2025-12-01 00:00:00'),

    -- 2026 monthly partitions
    partition mh_202601 values less than ('2026-02-01 00:00:00'),
    partition mh_202603 values less than ('2026-04-01 00:00:00'),
    partition mh_202605 values less than ('2026-06-01 00:00:00'),
    partition mh_202607 values less than ('2026-08-01 00:00:00'),
    partition mh_202609 values less than ('2026-10-01 00:00:00'),
    partition mh_202611 values less than ('2026-12-01 00:00:00'),

    -- 2027 monthly partitions
    partition mh_202701 values less than ('2027-02-01 00:00:00'),
    partition mh_202703 values less than ('2027-04-01 00:00:00'),
    partition mh_202705 values less than ('2027-06-01 00:00:00'),
    partition mh_202707 values less than ('2027-08-01 00:00:00'),
    partition mh_202709 values less than ('2027-10-01 00:00:00'),
    partition mh_202711 values less than ('2027-12-01 00:00:00'),

    -- 2028 monthly partitions
    partition mh_202801 values less than ('2028-02-01 00:00:00'),
    partition mh_202803 values less than ('2028-04-01 00:00:00'),
    partition mh_202805 values less than ('2028-06-01 00:00:00'),
    partition mh_202807 values less than ('2028-08-01 00:00:00'),
    partition mh_202809 values less than ('2028-10-01 00:00:00'),

    -- Future partition, avoid insertion failure for unexpected time data
    partition mh_future values less than ('9999-01-01 00:00:00')
);
-- Add table and column comments
comment on table coss_dm.dm_wtw_opc_data_hst_mini_month is 'Water Treatment Work Tag Opc History Data';
comment on column coss_dm.dm_wtw_opc_data_hst_mini_month.installation_id is 'Installation ID';
comment on column coss_dm.dm_wtw_opc_data_hst_mini_month.tag_name_en is 'Tag Name';
comment on column coss_dm.dm_wtw_opc_data_hst_mini_month.tag_value is 'Tag Value';
comment on column coss_dm.dm_wtw_opc_data_hst_mini_month.tag_value_avg is 'Tag Value Avg';
comment on column coss_dm.dm_wtw_opc_data_hst_mini_month.tag_value_min is 'Tag Value Min';
comment on column coss_dm.dm_wtw_opc_data_hst_mini_month.tag_value_max is 'Tag Value Max';
comment on column coss_dm.dm_wtw_opc_data_hst_mini_month.tag_value_avg is 'Tag Value Avg';
comment on column coss_dm.dm_wtw_opc_data_hst_mini_month.tag_value_min is 'Tag Value Min';
comment on column coss_dm.dm_wtw_opc_data_hst_mini_month.tag_value_max is 'Tag Value Max';
comment on column coss_dm.dm_wtw_opc_data_hst_mini_month.quality is 'Quality';
comment on column coss_dm.dm_wtw_opc_data_hst_mini_month.tag_time is 'Tag Time';
comment on column coss_dm.dm_wtw_opc_data_hst_mini_month.dm_update_time is 'Update Time';
comment on column coss_dm.dm_wtw_opc_data_hst_mini_month.dm_load_time is 'Load Time';
```





# DIM

## create table 

```sql
drop table if exists coss_dim.dim_wtw_tag_info;
create table if not exists coss_dim.dim_wtw_tag_info (
	installation_id varchar(50) not null, -- Installation ID
	region_abbr varchar(50) null, -- Region Abbreviation
	wtw_name_en varchar(100) null, -- Water Treatments Work English Name 
	wtw_name_cn varchar(100) null, -- Water Treatments Work Chinese Name 
	wtw_name_tc varchar(100) null, -- Water Treatments Work Traditional Chinese Name 
	tag_name_en varchar(100) not null, -- Tag English Name 
	tag_name_cn varchar(100) null, -- Tag Chinese Name 
	tag_name_tc varchar(100) null, -- Tag Traditional Chinese Name 
	units varchar(20) null, -- Tag Units
	water_type_code varchar(20) null,
	category varchar(20) null,
	tag_type varchar(20) null, -- Tag Type
	dim_update_time timestamp(6) null, -- Update Time
	dim_load_time timestamp(6) null, -- Load Time
	primary key (installation_id, tag_name_en)
)
with (
	orientation=row,
	compression=no,
	storage_type=ustore,
	segment=off
);
comment on table coss_dim.dim_wtw_tag_info is 'Water Treatment Work Tag Information';

-- Column comments

comment on column coss_dim.dim_wtw_tag_info.installation_id is 'Installation ID';
comment on column coss_dim.dim_wtw_tag_info.region_abbr is 'Region Abbreviation';
comment on column coss_dim.dim_wtw_tag_info.wtw_name_en is 'Water Treatments Work English Name';
comment on column coss_dim.dim_wtw_tag_info.wtw_name_cn is 'Water Treatments Work Chinese Name';
comment on column coss_dim.dim_wtw_tag_info.wtw_name_tc is 'Water Treatments Work Traditional Chinese Name';
comment on column coss_dim.dim_wtw_tag_info.tag_name_en is 'Tag English Name';
comment on column coss_dim.dim_wtw_tag_info.tag_name_cn is 'Tag Chinese Name';
comment on column coss_dim.dim_wtw_tag_info.tag_name_tc is 'Tag Traditional Chinese Name';
comment on column coss_dim.dim_wtw_tag_info.units is 'Tag Units';
comment on column coss_dim.dim_wtw_tag_info.water_type_code is 'Water Type Code';
comment on column coss_dim.dim_wtw_tag_info.category is 'Monitoring Category';
comment on column coss_dim.dim_wtw_tag_info.tag_type is 'Monitoring Type';
comment on column coss_dim.dim_wtw_tag_info.dim_update_time is 'Update Time';
comment on column coss_dim.dim_wtw_tag_info.dim_load_time is 'Load Time';

```

## select sql

```sql
insert into coss_dim.dim_wtw_tag_info  
select 
installation_id installation_id,
region_abbr,
wtw_name_en,
wtw_name_cn,
wtw_name_tc,
tag_name_en,
substr(tag_name_cn,6) tag_name_cn,
substr(tag_name_tc,6) tag_name_tc,
units,
case when left(tag_name_cn,4) = '水厂出水' then 'WT_TW_000004'
     when left(tag_name_cn,4) = '水厂入水' then 'WT_RW_000001'
     else null 
end water_type_code,
case when tag_type in ('COLOR',
'DOC',
'TURBIDITY',
'CHLORINE',
'PH',
'FLUORIDE',
'TEMP',
'ORP',
'EC',
'CHL',
'DO',
'HC') then 'WATER QUALITY'
else tag_type 
end category,
tag_type,
current_timestamp dim_update_time,
current_timestamp dim_load_time
from coss_tmp.wtw_item_dia260921 where installation_id is not null 


```












http://192.168.206.207:12024/api/open/share/sensor/realtime


url: jdbc:postgresql://192.168.138.107:8000,192.168.138.98:8000,192.168.138.25:8000,192.168.138.120:8000/wsd_isit?loadBalanceHosts=true&refreshCNIpListTime=3





https://docs.qq.com/sheet/DT2VkTVJZbGtVTHhR?scene=3781f8af13549c71683bf254MUx9w1&tab=b5rs8p


https://docs.qq.com/sheet/DVG1CRE1wbExHWEVk?tab=o7lpt2



-- DROP TABLE coss_dm.dm_tmu_building_di;

CREATE TABLE coss_dm.dm_tmu_building_di (
	building_id varchar(16) NOT NULL, -- Building ID
	vb_id varchar(16) NULL, -- VB ID
	estate_id varchar(16) NULL, -- Estate ID
	building_name varchar(128) NOT NULL, -- Building Name
	"type" varchar(24) NOT NULL, -- Type
	building_csu_id varchar(24) NULL, -- Building CSU ID
	address varchar(256) NULL, -- Address
	population int8 NULL, -- Population
	meter_num int4 NULL, -- Number of Meters
	dm_update_time timestamp(6) NULL DEFAULT pg_systimestamp(), -- Data Loading Time
	dm_load_time timestamp(6) NULL DEFAULT pg_systimestamp(), -- Data Update Time
	PRIMARY KEY (building_id)
)
WITH (
	orientation=row,
	compression=no,
	storage_type=ustore,
	segment=off
);
COMMENT ON TABLE coss_dm.dm_tmu_building_di IS 'Building information';

-- Column comments

COMMENT ON COLUMN coss_dm.dm_tmu_building_di.building_id IS 'Building ID';
COMMENT ON COLUMN coss_dm.dm_tmu_building_di.vb_id IS 'VB ID';
COMMENT ON COLUMN coss_dm.dm_tmu_building_di.estate_id IS 'Estate ID';
COMMENT ON COLUMN coss_dm.dm_tmu_building_di.building_name IS 'Building Name';
COMMENT ON COLUMN coss_dm.dm_tmu_building_di."type" IS 'Type';
COMMENT ON COLUMN coss_dm.dm_tmu_building_di.building_csu_id IS 'Building CSU ID';
COMMENT ON COLUMN coss_dm.dm_tmu_building_di.address IS 'Address';
COMMENT ON COLUMN coss_dm.dm_tmu_building_di.population IS 'Population';
COMMENT ON COLUMN coss_dm.dm_tmu_building_di.meter_num IS 'Number of Meters';
COMMENT ON COLUMN coss_dm.dm_tmu_building_di.dm_update_time IS 'Data Loading Time';
COMMENT ON COLUMN coss_dm.dm_tmu_building_di.dm_load_time IS 'Data Update Time';



insert into coss_dm.dm_tmu_building_di
select 
building_id,
vb_id,
estate_id,
building_name,
type,
building_csu_id,
address,
population,
meter_num,
current_timestamp dm_update_time,
current_timestamp dm_load_time
from 
 coss_dws.dws_tmu_building_di




# dim

## coss_dim.dim_device_monitoring_point_info

```sql
drop table if exists coss_dim.dim_device_monitoring_point_info;

create table if not exists coss_dim.dim_device_monitoring_point_info (
    device_id        varchar(50) not null,
    device_code      varchar(120),
    device_name      varchar(255),
    region           varchar(50),
    type_code        varchar(120),
    type_desc        varchar(255),
    status           int4,
    business_code    varchar(120),
    business_desc    varchar(255),
    coordinate_x     numeric(20,6),
    coordinate_y     numeric(20,6),
    dim_update_time  timestamp(6) null default current_timestamp,
    dim_load_time    timestamp(6) null default current_timestamp,
    primary key (device_id)
);

comment on table coss_dim.dim_device_monitoring_point_info is 'Device Monitoring Point Information';
comment on column coss_dim.dim_device_monitoring_point_info.device_id        is 'Device ID';
comment on column coss_dim.dim_device_monitoring_point_info.device_code      is 'Device Code';
comment on column coss_dim.dim_device_monitoring_point_info.device_name      is 'Device Name';
comment on column coss_dim.dim_device_monitoring_point_info.region           is 'Region';
comment on column coss_dim.dim_device_monitoring_point_info.type_code        is 'Device Type Code';
comment on column coss_dim.dim_device_monitoring_point_info.type_desc        is 'Device Type Code Description';
comment on column coss_dim.dim_device_monitoring_point_info.status           is 'Status';
comment on column coss_dim.dim_device_monitoring_point_info.business_code    is 'Business Code';
comment on column coss_dim.dim_device_monitoring_point_info.business_desc    is 'Business Code Description';
comment on column coss_dim.dim_device_monitoring_point_info.coordinate_x     is 'X-Axis Coordinate';
comment on column coss_dim.dim_device_monitoring_point_info.coordinate_y     is 'Y-Axis Coordinate';
comment on column coss_dim.dim_device_monitoring_point_info.dim_update_time  is 'Update Time';
comment on column coss_dim.dim_device_monitoring_point_info.dim_load_time    is 'Load Time';
```



```sql
insert into coss_dim.dim_device_monitoring_point_info 
select 
t1.device_id,
t1.device_code,
t1.device_name,
case when region = 'HK&I' then 'HKI'
else t.region end region ,
'DE_TY_000006' type_code,
'Level Monitoring Point(Catchwater)' type_desc,
status,
'DE_BU_000001' business_code,
'Catchwater' business_desc,
t1.longitude coordinate_x,
t1.latitude coordinate_y,
current_timestamp dim_update_time,
current_timestamp  dim_load_time
from coss_tmp.device t  -- iot 数据表
inner join  coss_tmp.ods_cmsdms_tmu_permission_info_df t1 on t."name" = t1.device_name  -- cmsdms 接口数据
where business = 'ca'

```



## coss_dim.dim_device_sensor_info

```sql
drop table if exists coss_dim.dim_device_sensor_info;

create table if not exists coss_dim.dim_device_sensor_info (
    sensor_id        varchar(50) not null,
    device_id        varchar(50) not null,
    device_code      varchar(120),
    sensor_code      varchar(120) not null,
    sensor_name      varchar(100),
    unit             varchar(100),
    dim_update_time  timestamp(6) null default current_timestamp,
    dim_load_time    timestamp(6) null default current_timestamp,
    primary key (sensor_id, device_id)
);

comment on table coss_dim.dim_device_sensor_info is 'Device Sensor Information';
comment on column coss_dim.dim_device_sensor_info.sensor_id        is 'Sensor ID';
comment on column coss_dim.dim_device_sensor_info.device_id        is 'Device ID';
comment on column coss_dim.dim_device_sensor_info.device_code      is 'Device Code';
comment on column coss_dim.dim_device_sensor_info.sensor_code      is 'Sensor Code';
comment on column coss_dim.dim_device_sensor_info.sensor_name      is 'Sensor Name';
comment on column coss_dim.dim_device_sensor_info.unit             is 'Unit';
comment on column coss_dim.dim_device_sensor_info.dim_update_time  is 'Update Time';
comment on column coss_dim.dim_device_sensor_info.dim_load_time    is 'Load Time';
```



```sql
insert into coss_dim.dim_device_sensor_info
select 
    sensor_id        ,
    device_id        ,
    device_code      ,
    sensor_code      ,
    sensor_name      ,
    unit             ,
    current_timestamp dim_update_time  ,
    current_timestamp dim_load_time    
from  coss_tmp.ods_cmsdms_tmu_permission_info_df  -- CMSDMS 数据表
```



# DM

## coss_dm.dm_rws_catchwater_image_hst_mini_month

```sql
drop table if exists coss_dm.dm_rws_catchwater_image_hst_mini_month;

create table if not exists coss_dm.dm_rws_catchwater_image_hst_mini_month (
    id              varchar(50) not null,
    device_id       varchar(50) not null,
    device_code     varchar(120),
    utc_time        timestamp(6),
    photo           varchar(400),
    dm_update_time  timestamp(6) default current_timestamp,
    dm_load_time    timestamp(6) default current_timestamp,
    primary key (device_code, utc_time)
)
partition by range (utc_time)
(
    -- 2025 Monthly Partitions
    partition mh_202501 values less than ('2025-02-01 00:00:00'),
    partition mh_202503 values less than ('2025-04-01 00:00:00'),
    partition mh_202505 values less than ('2025-06-01 00:00:00'),
    partition mh_202507 values less than ('2025-08-01 00:00:00'),
    partition mh_202509 values less than ('2025-10-01 00:00:00'),
    partition mh_202511 values less than ('2025-12-01 00:00:00'),
    -- 2026 Monthly Partitions
    partition mh_202601 values less than ('2026-02-01 00:00:00'),
    partition mh_202603 values less than ('2026-04-01 00:00:00'),
    partition mh_202605 values less than ('2026-06-01 00:00:00'),
    partition mh_202607 values less than ('2026-08-01 00:00:00'),
    partition mh_202609 values less than ('2026-10-01 00:00:00'),
    partition mh_202611 values less than ('2026-12-01 00:00:00'),
    -- 2027 Monthly Partitions
    partition mh_202701 values less than ('2027-02-01 00:00:00'),
    partition mh_202703 values less than ('2027-04-01 00:00:00'),
    partition mh_202705 values less than ('2027-06-01 00:00:00'),
    partition mh_202707 values less than ('2027-08-01 00:00:00'),
    partition mh_202709 values less than ('2027-10-01 00:00:00'),
    partition mh_202711 values less than ('2027-12-01 00:00:00'),
    -- 2028 Monthly Partitions
    partition mh_202801 values less than ('2028-02-01 00:00:00'),
    partition mh_202803 values less than ('2028-04-01 00:00:00'),
    partition mh_202805 values less than ('2028-06-01 00:00:00'),
    partition mh_202807 values less than ('2028-08-01 00:00:00'),
    partition mh_202809 values less than ('2028-10-01 00:00:00'),
    -- Future Partition
    partition mh_future values less than ('9999-01-01 00:00:00')
);

comment on table coss_dm.dm_rws_catchwater_image_hst_mini_month is 'Catchwater Monitoring Image History Data';
comment on column coss_dm.dm_rws_catchwater_image_hst_mini_month.id              is 'ID';
comment on column coss_dm.dm_rws_catchwater_image_hst_mini_month.device_id       is 'Device ID';
comment on column coss_dm.dm_rws_catchwater_image_hst_mini_month.device_code     is 'Device Code';
comment on column coss_dm.dm_rws_catchwater_image_hst_mini_month.utc_time        is 'UTC Time';
comment on column coss_dm.dm_rws_catchwater_image_hst_mini_month.photo           is 'Photo Url';
comment on column coss_dm.dm_rws_catchwater_image_hst_mini_month.dm_update_time   is 'Update Time';
comment on column coss_dm.dm_rws_catchwater_image_hst_mini_month.dm_load_time     is 'Load Time';

```

## coss_dm.dm_rws_catchwater_image_rt_mini

```sql
drop table if exists coss_dm.dm_rws_catchwater_image_rt_mini;
create table if not exists coss_dm.dm_rws_catchwater_image_rt_mini (
    id              varchar(50) not null,
    device_id       varchar(50) not null,
    device_code     varchar(120),
    utc_time        timestamp(6),
    photo           varchar(400),
    dm_update_time  timestamp(6) default current_timestamp,
    dm_load_time    timestamp(6) default current_timestamp,
    primary key (device_code)
);

comment on table coss_dm.dm_rws_catchwater_image_rt_mini is 'Catchwater Monitoring Image Real Time Data';
comment on column coss_dm.dm_rws_catchwater_image_rt_mini.id              is 'ID';
comment on column coss_dm.dm_rws_catchwater_image_rt_mini.device_id       is 'Device ID';
comment on column coss_dm.dm_rws_catchwater_image_rt_mini.device_code     is 'Device Code';
comment on column coss_dm.dm_rws_catchwater_image_rt_mini.utc_time        is 'UTC Time';
comment on column coss_dm.dm_rws_catchwater_image_rt_mini.photo           is 'Photo Url';
comment on column coss_dm.dm_rws_catchwater_image_rt_mini.dm_update_time   is 'Update Time';
comment on column coss_dm.dm_rws_catchwater_image_rt_mini.dm_load_time     is 'Load Time';

```



## dm_rws_sensor_monitored_hst_mini_month

```sql
-- Drop table if it exists
--  drop table if exists coss_dm.dm_rws_sensor_monitored_hst_mini_month;

-- Create table with range partition by sensor_time
create table if not exists coss_dm.dm_rws_sensor_monitored_hst_mini_month (
    device_id              varchar(100),
    sensor_id     varchar(100),
    sensor_value    decimal(20,6),
    sensor_time     timestamp(6),
    dm_update_time  timestamp(6) default current_timestamp,
    dm_load_time    timestamp(6) default current_timestamp,
    primary key (device_id,sensor_id, sensor_time)
)
partition by range (sensor_time) (
    -- 2025 monthly partitions
    partition mh_202501 values less than ('2025-02-01 00:00:00'),
    partition mh_202503 values less than ('2025-04-01 00:00:00'),
    partition mh_202505 values less than ('2025-06-01 00:00:00'),
    partition mh_202507 values less than ('2025-08-01 00:00:00'),
    partition mh_202509 values less than ('2025-10-01 00:00:00'),
    partition mh_202511 values less than ('2025-12-01 00:00:00'),

    -- 2026 monthly partitions
    partition mh_202601 values less than ('2026-02-01 00:00:00'),
    partition mh_202603 values less than ('2026-04-01 00:00:00'),
    partition mh_202605 values less than ('2026-06-01 00:00:00'),
    partition mh_202607 values less than ('2026-08-01 00:00:00'),
    partition mh_202609 values less than ('2026-10-01 00:00:00'),
    partition mh_202611 values less than ('2026-12-01 00:00:00'),

    -- 2027 monthly partitions
    partition mh_202701 values less than ('2027-02-01 00:00:00'),
    partition mh_202703 values less than ('2027-04-01 00:00:00'),
    partition mh_202705 values less than ('2027-06-01 00:00:00'),
    partition mh_202707 values less than ('2027-08-01 00:00:00'),
    partition mh_202709 values less than ('2027-10-01 00:00:00'),
    partition mh_202711 values less than ('2027-12-01 00:00:00'),

    -- 2028 monthly partitions
    partition mh_202801 values less than ('2028-02-01 00:00:00'),
    partition mh_202803 values less than ('2028-04-01 00:00:00'),
    partition mh_202805 values less than ('2028-06-01 00:00:00'),
    partition mh_202807 values less than ('2028-08-01 00:00:00'),
    partition mh_202809 values less than ('2028-10-01 00:00:00'),

    -- Future partition, avoid insertion failure for unexpected time data
    partition mh_future values less than ('9999-01-01 00:00:00')
);

-- Add table comment
comment on table coss_dm.dm_rws_sensor_monitored_hst_mini_month
    is 'Sensor Monitoring History Data';

-- Add column comments
comment on column coss_dm.dm_rws_sensor_monitored_hst_mini_month.device_id
    is 'Device ID';
comment on column coss_dm.dm_rws_sensor_monitored_hst_mini_month.sensor_id
    is 'Sensor ID';
comment on column coss_dm.dm_rws_sensor_monitored_hst_mini_month.sensor_value
    is 'Sensor Value';
comment on column coss_dm.dm_rws_sensor_monitored_hst_mini_month.sensor_time
    is 'Sensor Time';
comment on column coss_dm.dm_rws_sensor_monitored_hst_mini_month.dm_update_time
    is 'Data Update Time';
comment on column coss_dm.dm_rws_sensor_monitored_hst_mini_month.dm_load_time
    is 'Data Loading Time';
```

```sql
insert into coss_dm.dm_rws_sensor_monitored_hst_mini_month 
select 
device_id,
sensor_id,
sensor_value,
to_timestamp(time::bigint / 1000.0) sensor_time,
current_timestamp dm_update_time,
current_timestamp dm_load_time
from coss_ods.ods_cmsdms_tmu_sensor_data_rt_minf  where device_id in 
(select device_id  from coss_ods.ods_cmsdms_tmu_permission_info_df where 
device_name like '%Catchwater%'  
and (longitude is not null 
and latitude is not null )and coordinate_system = 'HK1980'
and sensor_id = 'level')
and sensor_id = 'level'
```







## dm_rws_sensor_monitored_rt_mini

```sql
create table if not exists coss_dm.dm_rws_sensor_monitored_rt_mini (
    device_id       varchar(100),
    sensor_id       varchar(100),
    sensor_value    decimal(20,6),
    sensor_time     timestamp(6),
    dm_update_time  timestamp(6) default current_timestamp,
    dm_load_time    timestamp(6) default current_timestamp,
    primary key (device_id,sensor_id)
);
-- Add table comment
comment on table coss_dm.dm_rws_sensor_monitored_rt_mini
    is 'Sensor Monitoring Real Time Data';
-- Add column comments
comment on column coss_dm.dm_rws_sensor_monitored_rt_mini.device_id
    is 'Device ID';
comment on column coss_dm.dm_rws_sensor_monitored_rt_mini.sensor_id
    is 'Sensor ID';
comment on column coss_dm.dm_rws_sensor_monitored_rt_mini.sensor_value
    is 'Sensor Value';
comment on column coss_dm.dm_rws_sensor_monitored_rt_mini.sensor_time
    is 'Sensor Time';
comment on column coss_dm.dm_rws_sensor_monitored_rt_mini.dm_update_time
    is 'Data Update Time';
comment on column coss_dm.dm_rws_sensor_monitored_rt_mini.dm_load_time
    is 'Data Loading Time';
    
```

```sql
insert into coss_dm.dm_rws_sensor_monitored_rt_mini 
select 
device_id,
sensor_id,
sensor_value,
to_timestamp(time::bigint / 1000.0) sensor_time,
current_timestamp dm_update_time,
current_timestamp dm_load_time
from coss_ods.ods_cmsdms_tmu_sensor_data_rt_minf  where device_id in 
(select device_id  from coss_ods.ods_cmsdms_tmu_permission_info_df where 
device_name like '%Catchwater%'  
and (longitude is not null 
and latitude is not null )and coordinate_system = 'HK1980'
and sensor_id = 'level')
and sensor_id = 'level'
```





## dm_tmu_sensor_data_mini_month(在用)

```sql
-- Drop table if it exists
--  drop table if exists coss_dm.dm_tmu_sensor_data_mini_month;

-- Create table with range partition by sensor_time
create table if not exists coss_dm.dm_tmu_sensor_data_mini_month (
    id              varchar(100),
    sensor_code     varchar(100),
    sensor_value    decimal(20,6),
    sensor_time     timestamp(6),
    dm_update_time  timestamp(6) default current_timestamp,
    dm_load_time    timestamp(6) default current_timestamp,
    primary key (sensor_code, sensor_time)
)
partition by range (sensor_time) (
    -- 2025 monthly partitions
    partition mh_202501 values less than ('2025-02-01 00:00:00'),
    partition mh_202503 values less than ('2025-04-01 00:00:00'),
    partition mh_202505 values less than ('2025-06-01 00:00:00'),
    partition mh_202507 values less than ('2025-08-01 00:00:00'),
    partition mh_202509 values less than ('2025-10-01 00:00:00'),
    partition mh_202511 values less than ('2025-12-01 00:00:00'),

    -- 2026 monthly partitions
    partition mh_202601 values less than ('2026-02-01 00:00:00'),
    partition mh_202603 values less than ('2026-04-01 00:00:00'),
    partition mh_202605 values less than ('2026-06-01 00:00:00'),
    partition mh_202607 values less than ('2026-08-01 00:00:00'),
    partition mh_202609 values less than ('2026-10-01 00:00:00'),
    partition mh_202611 values less than ('2026-12-01 00:00:00'),

    -- 2027 monthly partitions
    partition mh_202701 values less than ('2027-02-01 00:00:00'),
    partition mh_202703 values less than ('2027-04-01 00:00:00'),
    partition mh_202705 values less than ('2027-06-01 00:00:00'),
    partition mh_202707 values less than ('2027-08-01 00:00:00'),
    partition mh_202709 values less than ('2027-10-01 00:00:00'),
    partition mh_202711 values less than ('2027-12-01 00:00:00'),

    -- 2028 monthly partitions
    partition mh_202801 values less than ('2028-02-01 00:00:00'),
    partition mh_202803 values less than ('2028-04-01 00:00:00'),
    partition mh_202805 values less than ('2028-06-01 00:00:00'),
    partition mh_202807 values less than ('2028-08-01 00:00:00'),
    partition mh_202809 values less than ('2028-10-01 00:00:00'),

    -- Future partition, avoid insertion failure for unexpected time data
    partition mh_future values less than ('9999-01-01 00:00:00')
);

-- Add table comment
comment on table coss_dm.dm_tmu_sensor_data_mini_month
    is 'Terminal User Sensor Monitoring Data';

-- Add column comments
comment on column coss_dm.dm_tmu_sensor_data_mini_month.id
    is 'ID';
comment on column coss_dm.dm_tmu_sensor_data_mini_month.sensor_code
    is 'Sensor Code';
comment on column coss_dm.dm_tmu_sensor_data_mini_month.sensor_value
    is 'Sensor Value';
comment on column coss_dm.dm_tmu_sensor_data_mini_month.sensor_time
    is 'Sensor Time';
comment on column coss_dm.dm_tmu_sensor_data_mini_month.dm_update_time
    is 'Data Update Time';
comment on column coss_dm.dm_tmu_sensor_data_mini_month.dm_load_time
    is 'Data Loading Time      
```


   ```

   


1. 水质dev接口： http://10.66.169.58:8001/iot3/rest/api/v1/realtime.json
2. 与生产水位接口：http://10.66.110.106:8325
3. ISIT远传表接口：http://10.66.169.102:8330/share/data/sensor/moreDevRealtime

iuat dp
http://10.66.168.41:12345/dolphinscheduler/ui/login
iuat gaussdb
jdbc:postgresql://192.168.136.64:8000,192.168.136.61:8000,192.168.136.52:8000,192.168.136.206:8000/wsd?loadBalanceHosts=true&refreshCNIpListTime=3
coss/WsdUat@MS30F


jdbc:postgresql://192.168.130.137:8000,192.168.130.11:8000,192.168.130.213:8000,192.168.130.145:8000/wsd?autoBalance=true&refreshCNIpListTime=3









预生产	10.66.168.212	192.168.110.226
预生产	10.66.168.11	192.168.110.215
预生产	10.66.168.85	192.168.110.145
ISIT	10.66.168.7	192.168.102.75
ISIT	10.66.168.50	192.168.102.155
ISIT	10.66.168.121	192.168.102.84
IUAT	10.66.168.174	192.168.101.238
IUAT	10.66.168.41	192.168.101.138
IUAT	10.66.168.113	192.168.101.145
<img width="422" height="199" alt="image" src="https://github.com/user-attachments/assets/2a5c07aa-05b3-42e1-be27-4ef21e773bef" />



import requests

# 配置参数
BASE_URL = "http://10.66.110.106:8325"
APP_ID = "替换为你的真实appId"
HEADERS = {"appId": APP_ID, "Content-Type": "application/json"}

def get_permission_data(page_no=1, page_size=10, device_codes=None, business_type=None):
    url = f"{BASE_URL}/share/data/permission"
    payload = {"pageNo": page_no, "pageSize": page_size}
    if device_codes:
        payload["deviceCodes"] = device_codes
    if business_type:
        payload["businessType"] = business_type

    resp = requests.post(url, json=payload, headers=HEADERS)
    resp.raise_for_status()  # 抛出http异常
    res = resp.json()
    return res if res.get("success") else None

# 示例调用
if __name__ == "__main__":
    data = get_permission_data(page_no=1, page_size=10)
    if data:
        records = data["data"]["records"]
        print(f"总条数：{data['data']['total']}")
        for item in records:
            print("设备编码：", item["deviceCode"])




			

curl -X POST --url "http://10.66.110.106:8325/share/data/permission" \
-H "appId: none" \
-H "Content-Type: application/json" \
-d '{
  "deviceCodes": [],
  "pageSize": 10,
  "pageNo": 1
}'

{"success":true,"code":200,"message":"success","data":{"records":[],"total":0,"size":10,"current":1,"orders":[{"column":"sort_num","asc":true},{"column":"update_time","asc":false}],"optimizeCountSql":true,"searchCount":true,"optimizeJoinOfCountSql":true,"maxLimit":null,"countId":null,"pages":0},"timestamp":1783491271051,"requestId":"LZXAQC4TalMTa3hVVMc5","msg":"success"}





curl -X POST --url "http://10.66.110.106:8325/share/data/sensor/realtime" \
-H "Content-Type: application/json" \
-d  '{
    "sensorCodes": [
        "WLIS_1023_voltage_1",
        "WLIS_1023_voltage_2",
        "WLIS_1023_digital_in_1"
    ]
}'



{"success":true,"code":200,"message":"success",
"data":[{"snsCode":"WLIS_1023_voltage_1"}
,{"snsCode":"WLIS_1023_voltage_2"},
{"snsCode":"WLIS_1023_digital_in_1"}],"timestamp":1783482568080,"requestId":"xhQIsn4O1KyBbnZUekOe","msg":"success"}





<img width="158" height="23" alt="image" src="https://github.com/user-attachments/assets/489e8a17-49ce-4daa-838e-859e2c5e44bb" />

 /share/data/sensor/realtime


{
    "sensorCodes": [
        "WLIS_1023_voltage_1",
        "WLIS_1023_voltage_2",
        "WLIS_1023_digital_in_1"
    ]
}




curl -X POST --url "http://10.66.110.106:8325/share/data/sensor/realtime" \
-H "Content-Type: application/json" \
-d {
    "sensorCodes": [
        "WLIS_1023_voltage_1",
        "WLIS_1023_voltage_2",
        "WLIS_1023_digital_in_1"
    ]
}






curl -X POST --url "http://10.66.110.106:8325/share/data/permission" \
-H "Content-Type: application/json" \
-d '{
  "deviceCodes": [],
  "pageSize": 10,
  "pageNo": 1
}'




<img width="3436" height="1594" alt="image" src="https://github.com/user-attachments/assets/38066cb6-0ceb-443b-9d83-4797fc1e6314" />




drop table if exists coss_dm.dm_tmu_sensor_data_minf;

create table if not exists coss_dm.dm_tmu_sensor_data_minf (
    id              varchar(100),
    sensor_code     varchar(100),
    sensor_value    decimal(20,6),
    sensor_time     timestamp(6),
    dm_update_time  timestamp(6) default current_timestamp,
    dm_load_time    timestamp(6) default current_timestamp,
    primary key (sensor_code)
);

-- Add table comment
comment on table coss_dm.dm_tmu_sensor_data_minf is 'Water Quality Realtime Data';

-- Add column comments
comment on column coss_dm.dm_tmu_sensor_data_minf.id is 'ID';
comment on column coss_dm.dm_tmu_sensor_data_minf.sensor_code is 'Sensor Code';
comment on column coss_dm.dm_tmu_sensor_data_minf.sensor_value is 'Sensor Value';
comment on column coss_dm.dm_tmu_sensor_data_minf.sensor_time is 'Sensor Time';
comment on column coss_dm.dm_tmu_sensor_data_minf.dm_update_time is 'Data Update Time';
comment on column coss_dm.dm_tmu_sensor_data_minf.dm_load_time is 'Data Loading Time';


-- ****************************************************************************************
-- Subject     Areas: Terminal User
-- Function Describe: Terminal User Monitoring For Water Quality
-- Create         By: dongmaochen
-- Create       Date: 2026-05-21
-- Modify Date                Modify By                    Modify Content
-- None                       None                         None
-- Source Table: coss_dwd.dwd_tmu_sensor_data_mini_month
-- Target Table: coss_dm.dm_tmu_sensor_data_minf
-- ****************************************************************************************
insert into coss_dm.dm_tmu_sensor_data_mini_month 
select 
    id,
    sensor_code,
    sensor_value,
    sensor_time,
    dm_update_time,
    dm_load_time
from (
    select 
        id,
        sensor_code,
        sensor_value,
        sensor_time,
        dm_update_time,
        dm_load_time,
        row_number() over (partition by sensor_code order by sensor_time desc) as rn
    from coss_dwd.dwd_tmu_sensor_data_mini_month
    where dwd_update_time >= '${dm_update_time}'
) t
where rn = 1
on duplicate key update nothing






https://10.66.110.21:6443/arcgis/rest/services/MSC/MSC/MapServer/0/query




https://10.66.168.83/dm/topic/waterQualityComplaint/waterQualityPoint/position



预生产DP
 http://10.66.168.212:12345/dolphinscheduler/ui/login

预生产GaussDB
jdbc:postgresql://10.66.169.52:8000,10.66.169.59:8000,10.66.169.76:8000,10.66.169.225:8000/wsd?loadBalanceHosts=true&refreshCNIpListTime=3
账号：coss
密码:WsdUat@MS30F



-- coss_dim.dim_wtw_installation_info definition

-- Drop table

-- DROP TABLE coss_dim.dim_wtw_installation_info;

CREATE TABLE coss_dim.dim_wtw_installation_info (
	asset_id numeric(11) NOT NULL, -- Asset Id 
	asset_name varchar(120) NULL, -- Asset Name
	asset_desc varchar(120) NULL, -- Asset Descrip
	installation_id varchar(36) NULL, -- Installation ID
	loca_code varchar(15) NULL, -- Local Code
	region_abbr varchar(150) NULL, -- Region
	i_type_id numeric(11) NULL, -- Installation Type Id 
	i_type_code varchar(150) NULL, -- Installation Code 
	i_type_desc varchar(150) NULL, -- Installation Type Descrip
	dim_update_time timestamp(6) NULL DEFAULT pg_systimestamp(), -- Dm Update Time
	dim_load_time timestamp(6) NULL DEFAULT pg_systimestamp(), -- Dm Load Time
	CONSTRAINT dim_wtw_installation_info_pkey PRIMARY KEY (asset_id)
)
WITH (
	orientation=row,
	compression=no
);
COMMENT ON TABLE coss_dim.dim_wtw_installation_info IS 'The Water Treatment Works Items';

-- Column comments

COMMENT ON COLUMN coss_dim.dim_wtw_installation_info.asset_id IS 'Asset Id ';
COMMENT ON COLUMN coss_dim.dim_wtw_installation_info.asset_name IS 'Asset Name';
COMMENT ON COLUMN coss_dim.dim_wtw_installation_info.asset_desc IS 'Asset Descrip';
COMMENT ON COLUMN coss_dim.dim_wtw_installation_info.installation_id IS 'Installation ID';
COMMENT ON COLUMN coss_dim.dim_wtw_installation_info.loca_code IS 'Local Code';
COMMENT ON COLUMN coss_dim.dim_wtw_installation_info.region_abbr IS 'Region';
COMMENT ON COLUMN coss_dim.dim_wtw_installation_info.i_type_id IS 'Installation Type Id ';
COMMENT ON COLUMN coss_dim.dim_wtw_installation_info.i_type_code IS 'Installation Code ';
COMMENT ON COLUMN coss_dim.dim_wtw_installation_info.i_type_desc IS 'Installation Type Descrip';
COMMENT ON COLUMN coss_dim.dim_wtw_installation_info.dim_update_time IS 'Dm Update Time';
COMMENT ON COLUMN coss_dim.dim_wtw_installation_info.dim_load_time IS 'Dm Load Time';

-- Permissions

ALTER TABLE coss_dim.dim_wtw_installation_info OWNER TO gddst01;
GRANT ALL ON TABLE coss_dim.dim_wtw_installation_info TO gddst01;






-- coss_dm.dm_srs_daily_sr_wl_qty_item_di definition

-- Drop table

-- DROP TABLE coss_dm.dm_srs_daily_sr_wl_qty_item_di;

CREATE TABLE coss_dm.dm_srs_daily_sr_wl_qty_item_di (
	sr_id varchar(50) NOT NULL, -- Service Reservoir Id
	i_code varchar(50) NULL, -- Installation Code
	sr_name varchar(200) NULL, -- Service Reservoir Name En 
	sr_cname varchar(300) NULL, -- Service Reservoir Name Tc 
	rpt_label varchar(100) NULL, -- Report Label
	region_code varchar(50) NULL, -- Region Code
	sub_region varchar(50) NULL, -- Sub Region
	region_name varchar(50) NULL, -- Region Name En
	region_cname varchar(50) NULL, -- Region Name Tc
	region_ind varchar(50) NULL, -- Region Ind
	w_type varchar(50) NULL, -- Water Type
	w_type_desc varchar(50) NULL, -- Water Type Describe
	a_wl numeric(20, 5) NULL, -- A Water Level
	b_wl numeric(20, 5) NULL, -- B Water Level 
	a_storage numeric(20, 5) NULL,
	b_storage numeric(20, 5) NULL, -- B Water Storage 
	tot_storage numeric(20, 5) NULL, -- Total Volume Of Water In A+ B+..+R.  Unit Is In Cu M
	qty_del numeric(20, 5) NULL, -- Qty Del
	rec_dt timestamp(6) NOT NULL, -- Rec Date
	dm_update_time timestamp(6) NULL DEFAULT pg_systimestamp(), -- Dm Update Time
	dm_load_time timestamp(6) NULL DEFAULT pg_systimestamp(), -- Dm Load Time
	CONSTRAINT dm_srs_daily_sr_wl_qty_item_di_pkey PRIMARY KEY (sr_id, rec_dt)
)
WITH (
	orientation=row,
	compression=no
);
COMMENT ON TABLE coss_dm.dm_srs_daily_sr_wl_qty_item_di IS 'Service Reservoir Water Level And Qty_del Detail';

-- Column comments

COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.sr_id IS 'Service Reservoir Id';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.i_code IS 'Installation Code';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.sr_name IS 'Service Reservoir Name En ';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.sr_cname IS 'Service Reservoir Name Tc ';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.rpt_label IS 'Report Label';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.region_code IS 'Region Code';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.sub_region IS 'Sub Region';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.region_name IS 'Region Name En';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.region_cname IS 'Region Name Tc';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.region_ind IS 'Region Ind';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.w_type IS 'Water Type';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.w_type_desc IS 'Water Type Describe';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.a_wl IS 'A Water Level';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.b_wl IS 'B Water Level ';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.b_storage IS 'B Water Storage ';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.tot_storage IS 'Total Volume Of Water In A+ B+..+R.  Unit Is In Cu M';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.qty_del IS 'Qty Del';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.rec_dt IS 'Rec Date';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.dm_update_time IS 'Dm Update Time';
COMMENT ON COLUMN coss_dm.dm_srs_daily_sr_wl_qty_item_di.dm_load_time IS 'Dm Load Time';

-- Permissions

ALTER TABLE coss_dm.dm_srs_daily_sr_wl_qty_item_di OWNER TO gddst01;
GRANT ALL ON TABLE coss_dm.dm_srs_daily_sr_wl_qty_item_di TO gddst01;






ods_iot_extract_device_info_day
http://10.66.169.58:8001/iot3/rest/api/v1/realtime.json


drop table if exists coss_ods.ods_iot_tmu_device_info_df;

create table if not exists coss_ods.ods_iot_tmu_device_info_df (
    device_code      varchar(200),
    device_name      varchar(200),
    sensor_id        varchar(200),
    sensor_name      varchar(200),
    sensor_unit      varchar(120),
    ods_update_time  timestamp(6) null default pg_systimestamp(),
    ods_load_time    timestamp(6) null default pg_systimestamp(),
    primary key (device_code)
);

comment on table coss_ods.ods_iot_tmu_device_info_df is 'Device Info';
comment on column coss_ods.ods_iot_tmu_device_info_df.device_code is 'Device Code';
comment on column coss_ods.ods_iot_tmu_device_info_df.device_name is 'Device Name';
comment on column coss_ods.ods_iot_tmu_device_info_df.sensor_id is 'Sensorid';
comment on column coss_ods.ods_iot_tmu_device_info_df.sensor_name is 'Sensor Name';
comment on column coss_ods.ods_iot_tmu_device_info_df.sensor_unit is 'Sensor Unit';
comment on column coss_ods.ods_iot_tmu_device_info_df.ods_update_time is 'Ods Update Time';
comment on column coss_ods.ods_iot_tmu_device_info_df.ods_load_time is 'Ods Load Time';













http://10.66.169.102:8330/share/data/sensor/moreDevRealtime

root@wsd-server02:~# telnet 10.66.169.102 8330
Trying 10.66.169.102...
telnet: Unable to connect to remote host: Connection refused











 





pems.t_dic_district   -- 关联运作区和行政区
pems.t_dic_sub_district   -- 关联运作区和行政区
pems.t_dic_bigclass   -- 关联投诉类型
-- 关联工单状态
pems.t_sys_dict  -- 关联渠道码表
pems.t_sys_dict  -- 水质类型编码




    
    
    
    
    
    COSS系统在预生产环境访问EMIS接口报错，需要您协助帮忙解决，五个接口报错内容如下：
1. 访问接口：https://wiki.sis2.wsd.gov/ems/webresources/reports?loc_id=24&from=2023-01-01&to=2023-02-28
报错内容：(conn=43276) Table 'mysql2.report_pump' doesn't exist Query: SELECT LEFT(Report_Id,LENGTH(Report_Id)-6) AS asset_id, RIGHT(Report_Id,6) as ym, Hours_Run_This_Month, Pump_Number, Water_Pumped_This_Month, pd.Name as drive, pc.Name as category, del.Name as destination, del.ID AS dest_id, Average_Head_Suct, Average_Head_Del FROM report_pump rp INNER JOIN pump_delivery_to del ON rp.Delivery_To_Id=del.ID INNER JOIN pump_category pc ON rp.Category_Id = pc.ID INNER JOIN pump_drive pd ON rp.Drive_Id = pd.ID HAVING asset_id = ? AND ym BETWEEN ? AND ? ORDER BY ym,Pump_Number Parameters: [24, 202301, 202302]

2. 访问接口：https://wiki.sis2.wsd.gov/ems/webresources/bills?from=2023-01-01&to=2023-01-31
报错内容：{"exception":{"class":"SQLException","message":"(conn=43276) Table 'mysql2.billing' doesn't exist Query: SELECT b.Date, a.Name, t.Name , b.kWh_On_Peak, b.kWh_Off_Peak, b.kVA_On_Peak, b.kVA_Off_Peak, b.Payout, t.Description, a.ID  FROM billing b INNER JOIN asset a ON b.Location_Code_Id=a.ID INNER JOIN tariff t ON b.Tariff_Id=t.ID WHERE b.Date >= ? AND b.Date<= ? ORDER BY a.Name, b.Date Parameters: [2023-01-01, 2023-01-31]"}}

3. 访问接口：https://wiki.sis2.wsd.gov/ems/webresources/assets
报错内容：[{"class":"SQLException","message":"(conn=43276) Table 'mysql2.asset' doesn't exist Query: SELECT a.ID, a.Name, a.Description, a.Location_Code, a.Account_No, a.Remarks, a.Active, a.Offical_Name as Official_Name, a.Station_Code, a.Billing_Active, a.Installation_number, r.Name as Region, r.Description as Region_Desc, t.Name as Type, t.Description as Type_Desc, ps_active, ecw_active, hkp_active, fy_active, 1 AS 1035_active, fw_portion, sw_portion, rw_portion, tw_portion FROM asset a INNER JOIN region r ON a.Region_Id=r.id INNER JOIN installation_type t ON a.Installation_Type_Id=t.ID   ORDER BY a.ID Parameters: []"}]

4. 访问接口：https://wiki.sis2.wsd.gov/ems/webresources/pumps
报错内容：[{"class":"SQLException","message":"(conn=43276) Table 'mysql2.pump_details' doesn't exist Query: SELECT p.Equipment_No, a.ID, a.Name, m.Name, p.Designed_Capacity, p.Designed_Stage, p.Running_Hour_Overhaul, p.LastOverhaulDate, p.Suspend FROM pump_details p INNER JOIN asset a ON a.ID=p.Asset_Id INNER JOIN pump_manufacturer m ON p.Manufacturer_Id=m.ID  ORDER BY p.Equipment_No Parameters: []"}]

5. 访问接口：https://wiki.sis2.wsd.gov/ems/webresources/tagnames
报错内容：HTTP Status 500 – Internal Server Error




Select count(*) from coss_ods.ods_sttss_rws_channel_flow_di_year where last_upd_dt >= ‘2025-07-16 00:00:00.00’;

Select count(*) from sttss.channel_flow where last_upd_dt >= ‘2025-07-16 00:00:00.00’;






https://wiki.sis2.wsd.gov/ems/webresources/reports?loc_id=24&from=2023-01-01&to=2023-02-28

https://wiki.sis2/wsd.gov/ems/webresources/bills?from=2023-01-01&to=2023-01-31


https://wiki.sis2.wsd.gov/ems/webresources/assets?id=1&id=2


https://wiki.sis2.wsd.gov/ems/webresources/pumps?equip-number=M503-10905&equip-number=M524-11325
https://wiki.sis2.wsd.gov/ems/webresources/tagnames?id=4&id=55


API_URL = 'http://10.66.169.58:8001/iot3/rest/api/v1/realtime.json'
