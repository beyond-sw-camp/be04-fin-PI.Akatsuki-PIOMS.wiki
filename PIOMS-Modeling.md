<details>
- DDD
    
    ```sql
    CREATE TABLE `product` (
    	`product_code`	INT	NOT NULL,
    	`product_name`	VARCHAR(255)	NOT NULL,
    	`product_price`	INT	NOT NULL,
    	`product_enroll_date`	DATE	NOT NULL,
    	`product_update_date`	DATE	NULL,
    	`product_content`	VARCHAR(255)	NOT NULL,
    	`product_color`	ENUM	NOT NULL,
    	`product_size`	INT	NOT NULL,
    	`product_total_count`	INT	NOT NULL,
    	`product_status`	ENUM	NOT NULL	COMMENT '상품 노출 , 판매 상태, 등록&수정 상태 등',
    	`product_exposure_status`	TINYINT	NOT NULL,
    	`product_notice_count`	INT	NOT NULL,
    	`product_dis_count`	INT	NULL	DEFAULT 0,
    	`product_count`	INT	NOT NULL,
    	`category_third_code`	INT	NOT NULL
    );
    
    CREATE TABLE `request` (
    	`request_code`	INT	NOT NULL,
    	`request_date`	DATE	NOT NULL,
    	`request_total_price`	INT	NOT NULL,
    	`request_condition`	TINYINT	NOT NULL,
    	`request_reason`	VARCHAR(255)	NOT NULL,
    	`franchise_code`	INT	NOT NULL,
    	`exchange_code`	INT	NOT NULL
    );
    
    CREATE TABLE `category_first` (
    	`category_first_code`	INT	NOT NULL,
    	`category_first_name`	VARCHAR(255)	NOT NULL,
    	`category_first_enroll_date`	DATE	NOT NULL,
    	`category_second_update_date`	DATE	NULL
    );
    
    CREATE TABLE `product_img` (
    	`product_image_code`	INT	NOT NULL,
    	`url`	VARCHAR(255)	NOT NULL,
    	`product_code`	INT	NOT NULL
    );
    
    CREATE TABLE `franchise` (
    	`franchise_code`	INT	NOT NULL,
    	`franchise_name`	VARCHAR(255)	NULL,
    	`franchise_address`	VARCHAR(255)	NULL,
    	`franchise_call`	VARCHAR(255)	NULL,
    	`franchise_enroll_date`	DATE	NOT NULL,
    	`franchise_update_date`	DATE	NULL,
    	`franchise_delete_date`	DATE	NULL,
    	`franchise_business_num`	VARCHAR(255)	NULL,
    	`franchise_delivery_date`	ENUM	NOT NULL,
    	`franchise_admin_code`	INT	NOT NULL,
    	`admin_code`	INT	NOT NULL,
    	`delivery_man_code`	INT	NOT NULL
    );
    
    CREATE TABLE `admin` (
    	`admin_code`	INT	NOT NULL,
    	`admin_name`	VARCHAR(255)	NOT NULL,
    	`admin_id`	VARCHAR(255)	NOT NULL,
    	`admin_pwd`	VARCHAR(255)	NOT NULL,
    	`admin_enroll_date`	DATE	NOT NULL,
    	`admin_update_date`	DATE	NULL,
    	`admin_delete_date`	DATE	NULL,
    	`admin_email`	VARCHAR(255)	NOT NULL,
    	`admin_phone`	VARCHAR(255)	NOT NULL,
    	`admin_access_number`	INT	NULL,
    	`admin_role`	VARCHAR(45)	NOT NULL,
    	`admin_status`	TINYINT	NOT NULL,
    	`admin_pwd_check`	INT	NOT NULL	DEFAULT 0
    );
    
    CREATE TABLE `request_product` (
    	`request_product_code`	INT	NOT NULL,
    	`request_product_count`	INT	NOT NULL,
    	`request_product_get_count`	INT	NULL,
    	`request_code`	INT	NOT NULL,
    	`product_code`	INT	NOT NULL
    );
    
    CREATE TABLE `category_second` (
    	`category_second_code`	INT	NOT NULL,
    	`category_second_name`	VARCHAR(255)	NOT NULL,
    	`category_second_enroll_date`	DATE	NOT NULL,
    	`categpry_secpnd_update_date`	DATE	NULL,
    	`category_first_code`	INT	NOT NULL
    );
    
    CREATE TABLE `category_third` (
    	`category_third_code`	INT	NOT NULL,
    	`category_third_name`	VARCHAR(255)	NOT NULL,
    	`category_third_enroll_date`	DATE	NOT NULL,
    	`category_third_update_date`	DATE	NULL,
    	`category_second_code`	INT	NOT NULL
    );
    
    CREATE TABLE `notice` (
    	`notice_code`	INT	NOT NULL,
    	`notice_title`	VARCHAR(255)	NOT NULL,
    	`notice_enroll_date`	DATE	NOT NULL,
    	`notice_content`	VARCHAR(255)	NOT NULL,
    	`notice_update_date`	DATE	NULL,
    	`admin_code`	INT	NOT NULL
    );
    
    CREATE TABLE `ask` (
    	`ask_code`	INT	NOT NULL,
    	`ask_content`	VARCHAR(255)	NOT NULL,
    	`ask_status`	ENUM	NOT NULL,
    	`ask_answer`	VARCHAR(255)	NULL,
    	`ask_enroll_date`	DATE	NOT NULL,
    	`ask_update_date`	DATE	NULL,
    	`ask_comment_date`	DATE	NULL,
    	`ask_title`	VARCHAR(255)	NOT NULL,
    	`franchise_owner_code`	INT	NOT NULL,
    	`admin_code`	INT	NOT NULL
    );
    
    CREATE TABLE `franchise_warehouse` (
    	`franchise_warehouse_code`	INT	NOT NULL,
    	`franchise_warehouse_total`	INT	NOT NULL	DEFAULT 0,
    	`franchise_warehouse_count`	INT	NOT NULL	DEFAULT 0,
    	`franchise_warehouse_enable`	INT	NOT NULL	DEFAULT 0,
    	`franchise_warehouse_favorite`	TINYINT	NULL,
    	`franchise_code`	INT	NOT NULL,
    	`product_code`	INT	NOT NULL
    );
    
    CREATE TABLE `franchise_owner` (
    	`franchise_owner_code`	INT	NOT NULL,
    	`franchise_owner_name`	VARCHAR(255)	NOT NULL,
    	`franchise_owner_id`	VARCHAR(255)	NOT NULL,
    	`franchise_owner_pwd`	VARCHAR(255)	NOT NULL,
    	`franchise_owner_email`	VARCHAR(255)	NOT NULL,
    	`franchise_owner_phone`	VARCHAR(255)	NOT NULL,
    	`franchise_owner_enroll_date`	DATE	NOT NULL,
    	`franchise_owner_update_date`	DATE	NULL,
    	`franchise_owner_delete_date`	DATE	NULL,
    	`franchise_owner_role`	VARCHAR(45)	NOT NULL,
    	`franchise_owner_pwd_check`	INT	NOT NULL	DEFAULT 0,
    	`franchise_owner_status`	TINYINT	NOT NULL
    );
    
    CREATE TABLE `delivery_man` (
    	`delivery_man_code`	INT	NOT NULL,
    	`delivery_man_name`	VARCHAR(255)	NOT NULL,
    	`delivery_man_id`	VARCHAR(255)	NOT NULL,
    	`delivery_man_pwd`	VARCHAR(255)	NOT NULL,
    	`delivery_man_phone`	VARCHAR(255)	NOT NULL,
    	`delivery_man_enroll_date`	DATE	NOT NULL,
    	`delivery_man_update_date`	DATE	NULL,
    	`delivery_man_delete_date`	DATE	NULL,
    	`delivery_man_role`	VARCHAR(45)	NOT NULL,
    	`delivery_man_pwd_check`	INT	NOT NULL	DEFAULT 0,
    	`delivery_man_status`	TINYINT	NOT NULL
    );
    
    CREATE TABLE `invoice` (
    	`invoice_code`	INT	NOT NULL,
    	`delivery_status`	ENUM	NOT NULL,
    	`delivery_date`	DATE	NOT NULL,
    	`order_code`	INT	NOT NULL
    );
    
    CREATE TABLE `specs` (
    	`specs_code`	INT	NOT NULL,
    	`specs_date`	DATE	NOT NULL,
    	`request_code`	INT	NOT NULL
    );
    
    CREATE TABLE `company` (
    	`company_code`	INT	NOT NULL,
    	`company_name`	VARCHAR(255)	NOT NULL,
    	`company_call`	VARCHAR(255)	NOT NULL,
    	`comapny_email`	VARCHAR(255)	NOT NULL,
    	`company_business_num`	VARCHAR(255)	NOT NULL,
    	`company_address`	VARCHAR(255)	NOT NULL,
    	`company_ceo`	VARCHAR(255)	NOT NULL,
    	`company_fax`	VARCHAR(255)	NOT NULL
    );
    
    CREATE TABLE `exchange` (
    	`exchange_code`	INT	NOT NULL,
    	`exchange_date`	DATE	NOT NULL,
    	`exchange_status`	TINYINT	NOT NULL,
    	`franchise_code`	INT	NOT NULL
    );
    
    CREATE TABLE `exchange_product` (
    	`exchange_product_code`	INT	NOT NULL,
    	`exchange_product_status`	ENUM	NOT NULL,
    	`exchange_product_count`	INT	NOT NULL,
    	`exchange_product_dis_count`	INT	NULL	DEFAULT 0,
    	`exchange_product_normal_count`	INT	NULL	DEFAULT 0,
    	`product_code`	INT	NOT NULL,
    	`exchange_code`	INT	NOT NULL
    );
    
    CREATE TABLE `log` (
    	`log_code`	INT	NOT NULL,
    	`log_changer`	VARCHAR(255)	NOT NULL,
    	`log_date`	DATE	NOT NULL,
    	`log_status`	ENUM	NOT NULL,
    	`log_content`	VARCHAR(255)	NOT NULL,
    	`log_target`	ENUM	NOT NULL
    );
    
    ```
</details>

### DB 물리 모델
<img width="998" alt="KakaoTalk_20240611_125519444" src="https://github.com/beyond-sw-camp/be04-fin-PI.Akatsuki-PIOMS/assets/101622086/858cd999-d80e-449b-8c0c-bd6d484dc75e">

### DB 논리 모델
<img width="998" alt="KakaoTalk_20240611_125508800" src="https://github.com/beyond-sw-camp/be04-fin-PI.Akatsuki-PIOMS/assets/101622086/d03bbd17-1ccd-4741-9cad-b9a1f8e20c12">

### DB DDD설계 (기획 이후 수정사항 미반영)
![image](https://github.com/beyond-sw-camp/be04-fin-PI.Akatsuki-PIOMS/assets/101622086/897dee18-2239-4274-b9f9-a9dcc3467a60)

### DB ERD 모델링
![image](https://github.com/beyond-sw-camp/be04-fin-PI.Akatsuki-PIOMS/assets/101622086/b8765f26-cbdb-4972-972e-f8c445c5b844)
