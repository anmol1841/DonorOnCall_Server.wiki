login
-----

Prefer via OATH OR ANY other secure password exchange mechanism.


# **/login**<br/>

### Input:<br/>
username // email id <br/>
password<br/>

### response
{
"code": "200"
"value":"Successfully logged in"
}


#  ** /register <br/>

### Input: <br/>
username <br/>
password <br/>
date_of_birth <br/>
blood_group <br/>
address //optional <br/>
address2 //optional <br/>
locality //optional <br/>
city optional <br/>
pincode optional <br/>
donor_or_recipient //required - donor, recipient or both 


###Output:
{ <br/> 
"code":"200"<br/> 
"value":"Registration was successful" <br/>
} <br/>
<br/>
OR<br/>
<br/>
{ <br/>
"code":"204" <br/>
"value":"Registration failed because the following fields missing: A,B, C" <br/>
} <br/>


/user/requestforblood

### Input: <br/>
user_id <br/>
date_time <br/>
lat <br/>
long <br/>
address <br/>
address2 <br/>
city <br/>
pincode <br/>
patientname <br/>
purpose <br/>
urgency (shown as how soon on ui) - show default options <br/>
<br/>
<br/>
### Response <br/>
<br/>
{<br/>
"code":"200"<br/>
"value": "Request Registered"<br/>
"tracking_id":"1111"<br/>
}<br/>


# /user/checkbloodrequest

### Input: <br/>
user_id <br/>
request_id <br/>
date_time <br/> 
<br/>
<br/>
### Response <br/>
<br/>
{<br/>
"code":"200"<br/>
"user_id": "101"<br/>
"tracking_id":"1111"<br/>
}<br/>


# /user/trackdonor

### Input: <br/>
user_id <br/>
request_id <br/>
tracking_id <br/> 
<br/>
<br/>
### Response <br/>
<br/>
{<br/>
"code":"200"<br/>
"lat": "101"<br/>
"long":"1111"<br/>
}<br/>