
## Registration
##### Request 
POST - URL : /register

    {
      "userName": "vishnu2abc",
      "email": "vishnu@ABC.com",
      "name": "vishnu",
      "bloodGroup": "0+ve",
      "dob": "24-03-1985",
      "password": "qwe",
      "confirmPassword": "qwe",
      "latitude": 0.01,
      "longitude": 0.02,
      "phoneNo": "12123"
    }

##### Response 

    // Successful Message
    {
      "status": "ok",
      "message": "Registration successful"
    }
    // Failed Message
    {
      "status": "failed",
      "message": "Registration Failed",
      "comments": [
        "userName : vishnua3ABC Exists !",
        "email : vishnua@ABC Exists !"
      ]
    }

### Login 


### Logout

### getDonors