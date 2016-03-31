Welcome to the DonorOnCall_Server wiki!
## Api Specs

### RegistrationApiHandler

To register a new user into the server side database

Endpoint

POST http://app.domain.com/api/register

Request:  
{
"username":username,
"name":name,
"dob":dob,
"bloodGroup":bloodGroup,
"password":password,

"latitude":latitude,
"longitude":longitude,
"phoneNo":phoneNo,
"email":email
}

Response: 
{
"status" :"ok",
            "message":"Registration successful"}


*************************************************************************

### Login:

End Point: http://app.domain.com/api/login

Request: 
{email
password,

}


Response:{
"status" :"ok",
"token":authToken,
"message":"Login successful"
}


**********************************************

### Edit Profile Handler

Endpoint

POST http://app.domain.com/api/editProfile


Request:
{
"token": "Apxxxxxxxxxxxxxxx"
}



And it will return the already existing details of the user that he can alter.



Response: 
{

            "status": "ok",
            "userId":userId,
            "bloodGroup" :bloodGroup,
            "name" :name,
            "dob" :dob,
	    "phoneNo": phoneNo
	    "email":email
            "message" : "Profile Details Loaded"
}



**********************************************************


### Update Profile Handler


This method is called to update the user profile info to the server database.
Request: 
{
"token": "Apxxxxxxxxxxxxxxx",
"name":name,
"dob":dob,
"blood_group":bloodGroup,
"phoneNo":phoneNo,
"email":email
}



Response:
{
"status":"ok",
"message":"Profile Updated" 
}

Endpoint

POST http://app.domain.com/api/updateProfile

******************************************************************
### Request For Blood


This method is called when the user request for blood, with this user will be added to the recipients table in the database.

Request: 
{	
	
	"bloodGroup":bloodGroup,
        "token":token,
        "hospitalName":hospitalName,
        "patientName":patientName,
        "purpose":purpose,
        "units":units,
        "howSoon":howSoon,
        "phoneNo":phoneNo,
        "latitude":latitude,
        "longitude":longitude,
}

Response: 
{ "status":"ok",
            "message":"New Recipient Added, waiting for Admin approval."

}


Endpoint

POST http://app.domain.com/api/requestForBlood

******************************************************************************


### AdminsApprovalReqAPI

This method is for the notification of Admins approval, if admin approves the request a new table in the database will be generated,
named as username_Recipient, having the list of all the donors with same bloodgroup sorted by distance.
  

Endpoint

POST http://app.domain.com/api/adminApproval
  

Request:
{
"blood_group":blood_group,
"admin_response":admin_response,
"latitude":latitude,
"longitude":longitude,
"email":email
"userId":userId
}

Response:
{
"status":"ok",
              "message":" List of donors according to distance is ready "
}
*********************************************************************


### DonorSideNotificationHandler

This method is for donor side notification, when called with a recipient username this will return the details of the recipient that to be served to the donor screen when he looks for recipients.

  

Endpoint

POST http://app.domain.com/api/donorNotification
  



Request:
{
"userId":userId
}

Response:
{
            "status":"ok",
            "patientName":patientName,
            "bloodGroup":bloodGroup,
            "phoneNo":phoneNo,
            "hospitalName":hospitalName,
            "latitude":latitude,
            "langitude":longitude,
            "message":"Blood Required for this patient"

}


********************************************************************************

### ProcessCompletion

This method is called when the recipient clicks the process completion option, giving the Donor_username, no of units, date. this will drop the username_Recipient table that was generated earlier. and save the data in a process_complete table.
  
Endpoint

POST http://app.domain.com/api/processComplete
  



Request:
{
"token":token,
"donationStatus" :donationStatus,
 "donorName":donorName,
 "donorUserId":donorUserId,
"noOfUnits":noOfUnits,
 "date":date,
 "blood_group":blood_group 
}
  

   Response:{
            "status":"Complete",
            "message":"Donation Process Complete."
}



************************************************


### Logout
  
End Point: http://app.domain.com/api/logout
  



Request:{
"token":token
}

Response:
{
"status" :"ok",
"message" :"Successfully Logged Out"
}

*****************************************

### GetDonors 

End Point: End Point: http://app.domain.com/api/getDonors

You have to call this method to get the an array[ ] of all the usernames of the donors sorted by distance, and of same blood group, for a particular recipient

Request:
{
"token":token}

Response:
{
"status" : "Complete",
"message" :"This array contains the list of donor username sorted with distance to the recipient",
"array" -> JsArray(z)
}
  
**************************************************************************************

### PendingAdminApproval  

This call will for the admin side, it will respond with an array of userIds which are pending for admin's approval.

Response:  
{         "status" : "Complete",
            "message" : "This array contains the list of userIds of recipients pending for admins reply "),
            "array":z}

End Point :  http://app.domain.com/api/pendingAdminsApproval
  

****************************************************************************
  
### PatientDetails

This method will return the details of the patients when asked by the admin before approval of any request. 
  
End Point:   http://app.domain.com/api/patientDetails
  Response: {  

              "status":"ok",
              "userId":userId,
              "bloodGroup":bloodGroup,
              "hospital_name":hospital_name,
              "name":name,
              "purpose":purpose,
              "phoneNo":phoneNo,
              "request_count":request_count,
              "how_soon":how_soon,
              "message":"Recipient Details Loaded"   
}
******************************************************
