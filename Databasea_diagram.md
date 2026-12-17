table "Prp 3 table"   {
  Product_ID varchar(255) [pk, not null]
  Flavor1 varchar(50)
  Flavor2 varchar(50)
  Flavor3 varchar(50)
  Flavor4 varchar(50)
  Flavor5 varchar(50)
  Flavor6 varchar(50)
  Flavor7 varchar(50)
  Flavor8 varchar(50)
  Flavor9 varchar(50)
  Flavor10 varchar(50)

  Batch1 varchar(50)
  Batch2 varchar(50)
  Batch3 varchar(50)
  Batch4 varchar(50)
  Batch5 varchar(50)
  Batch6 varchar(50)
  Batch7 varchar(50)
  Batch8 varchar(50)
  Batch9 varchar(50)
  Batch10 varchar(50)

  Size1 varchar(50)
  Size2 varchar(50)
  Size3 varchar(50)
  Size4 varchar(50)
  Size5 varchar(50)
  Size6 varchar(50)
  Size7 varchar(50)
  Size8 varchar(50)
  Size9 varchar(50)
  Size10 varchar(50)
  }

Table Process_List {
  id int [pk, increment]
  process_code varchar(50) [not null, unique]
  process_name varchar(100) [not null]
}

Table Process_Activities {
  id int [pk, increment]
  process_id int [not null, ref: > Process_List.id]
  activity_name varchar(255) [not null]
}

Table Activity_Conditions {
  id int [pk, increment]
  activity_id int [not null, ref: > Process_Activities.id]
  flavor varchar(100) [not null]
  size int [not null]
  spec_min decimal(8,2)
  spec_max decimal(8,2)

  need_result bool
  need_inform_feild1 bool
  need_inform_feild2 bool
}

Table Activity_Logs {
  id int [pk, increment]
  Product_ID vachar(255) [not null]
  batch_no vachar(50) [not null]
  condition_id int [not null, ref: > Activity_Conditions.id]
  start_time datetime
  stop_time datetime
  temperature decimal(8,2)
  recorded_by varchar(100)

  inform1 decimal(8,2)
  inform2 decimal(8,2)
  result integer(255)

}

Table 1_qa_specification {
  material_code nvarchar(50) [pk]
  material_name nvarchar(200) [not null]
}

Table Recipes {
  id          int [pk, increment]
  recipe_code nvarchar(50) [not null, unique]   
  flavor      nvarchar(100) [not null]          
  batch_size  int [not null]                   
  version     int [not null, default: 1]
  created_at  datetime [not null, default: `GETDATE()`]
  update_at datetime [not null, default: `GETDATE()`]
  group varchar() [not null]

  indexes { (flavor, batch_size, version) [unique] }
}

Table Recipe_Items {
  id            int [pk, increment]
  recipe_id     int [not null, ref: > Recipes.id]
  material_code nvarchar(50) [not null, ref: > 1_qa_specification.material_code]
  seq           int [not null]                     
  quantity      decimal(10,3) [not null]
}

Table Batch_Recipes {
  id          int [pk, increment]
  Product_ID  varchar(255) [not null]       
  batch_no    varchar(50)  [not null] 
  recipe_logs_id int      
  recipe_id   int [not null]
  status      varchar(20) [not null, default: 'in_progress']
  started_at  datetime [not null, default: `GETUTCDATE()`]
  started_by  varchar(100)

  indexes { (Product_ID, batch_no) [unique] }
}

Table Recipe_Logs {
  id             int [pk, increment]
  Product_ID     nvarchar(255) [not null]
  batch_no       nvarchar(50)  [not null]
  recipe_id      int [not null, ref: > Recipes.id]        
  recipe_item_id int [not null, ref: > Recipe_Items.id]
  material_code  nvarchar(50)  [not null]
  checking_ok     bit            
  checking_value  nvarchar(100)   
  sensory_ok      bit
  sensory_value   nvarchar(100)
  remark         nvarchar(500)
  recorded_by nvarchar
  indexes { (Product_ID, batch_no, recipe_item_id) [unique] }
}

table CIP_time_logs{
  id int [pk, increment]
  Product_ID     nvarchar(255) [not null]
  batch_no       nvarchar(50)  [not null]
  cpi_time_condition_id int   
  feild_value vachar
  finish_time varchar
  finish_date date
}

table CPI_conditions{
  id int [pk, increment]
  flavor nvarchar(100)
  batch_size integer
  cip_id integer
}

table CIP_time{
  id int [pk, increment]
  name  nvarchar(255) [not null]
  need_feild boolean
}

Ref: "Activity_Logs"."Product_ID" <> "Batch_Recipes"."Product_ID"
Ref: "Activity_Logs"."batch_no" <> "Batch_Recipes"."batch_no"
Ref: "Batch_Recipes"."recipe_logs_id" ?>? "Recipe_Logs"."id"
Ref: "CIP_time_logs"."Product_ID" <> "Batch_Recipes"."Product_ID"
Ref: "CIP_time_logs"."batch_no" <> "Batch_Recipes"."batch_no"
Ref: "CPI_conditions"."id" ?<? "CIP_time_logs"."cpi_time_condition_id"
Ref: "CIP_time"."id" ?<? "CPI_conditions"."cip_id"


Ref: "Prp 3 table"."Batch1" <>? "Batch_Recipes"."batch_no"
Ref: "Prp 3 table"."Batch2" <>? "Batch_Recipes"."batch_no"
Ref: "Prp 3 table"."Batch3" <>? "Batch_Recipes"."batch_no"
Ref: "Prp 3 table"."Batch4" <>? "Batch_Recipes"."batch_no"
Ref: "Prp 3 table"."Batch5" <>? "Batch_Recipes"."batch_no"
Ref: "Prp 3 table"."Batch6" <>? "Batch_Recipes"."batch_no"
Ref: "Prp 3 table"."Batch7" <>? "Batch_Recipes"."batch_no"
Ref: "Prp 3 table"."Batch8" <>? "Batch_Recipes"."batch_no"
Ref: "Prp 3 table"."Batch9" <>? "Batch_Recipes"."batch_no"
Ref: "Prp 3 table"."Batch10" <>? "Batch_Recipes"."batch_no"


Ref: "Prp 3 table"."Product_ID" <? "Batch_Recipes"."Product_ID"

Ref: "Recipes"."id" <? "Batch_Recipes"."recipe_id"
