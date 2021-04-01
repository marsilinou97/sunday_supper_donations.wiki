**input_donor**:
id, first_name, last_name, email_address, phone_number, address_line1, address_line2, city, state, zipcode

**input_donation**:
id, date_received, thanks_sent, comments, donor_id, user_id

**auth_user**:
id, password, last_login, is_superuser, username, first_name, last_name, email, is_staff, is_active, date_joined

**input_item**:
id, quantity, donation_id

**input_clothing**:
item_id, type_id

**input_food**:
item_id, name

**input_fund**:
item_id, amount,  type_id

**input_giftcard**:
item_id, amount, business_name_id

**input_miscellaneous**:
item_id, name

**input_business (enumeration for input_giftcard)**:
name

**input_clothingtype (enumeration for input_clothing)**:
name

**input_fundtype (enumeration for input_fund)**:
name

![](https://user-images.githubusercontent.com/36426490/112216289-909ad980-8bde-11eb-94d4-e095dd3a6898.png)