1) **User Login**
  <pre>
  SERVER_URI 	: 	http://www.brightlightventures.com/timetracker/index.php/api/login

  METHOD 	: 	POST

REQUEST DATA 	: 	{  
 			   "username":"test@printgreener.com",
 			   "password":"gp.@1234"
 			}

RESPONSE        : 
                  a) On sucessfull login gives 
                      {
                        "success": 1,
                        "user_details": {
                                       "id": "1",
                                       "type": "user",
                                       "email": "admin@printgreener.com",
                                       "auth_key": "eyJ0eXAiOiJKV1QiLCJhbG",
                                       "username":"John",
                                       "profile_pic":""
                                       "login_time":"2019:12:04 09:53:56"
                                        }
                      }
                      

                  b) On validation error like invalid email or invalid password it gives 

                      {
                         "success": 0,
                         "msg": "Invalid username or password!"
                      }
</pre>
2) **Task List**
<pre>
  SERVER_URI 	: 	http://www.brightlightventures.com/timetracker/index.php/api/task

  METHOD 	: 	POST

REQUEST DATA	:  {
 			      "id": 1
                              "page_no": 1 
                   }
HEADERS : {
               "Authorization-Key" : //auth_key from login API
           }

RESPONSE        : 
                  a) On Success

                     {
                      "success": 1,
                      "details": [
                                 {
                                  "project_name": "Sphere",
                                  "project_id": "1",
                                  "image_name": "",
                                  "task_name": "task5",
                                  "description" : "xx",
                                  "id": "4",
                                  "completed": "0",
                                  "time_details": [
                                      {
                                       "id": "7",
                                       "task_date": "2019-11-14",
                                       "start_time": "2019-11-13 16:19:14",
                                       "end_time": "2019-11-28 11:16:47",
                                       "task_description": null,
                                       "total_hours": "0",
                                       "total_minutes": "21298"
                                      },
                                      {
                                       "id": "11",
                                       "task_date": "2019-11-28",
                                       "start_time": "2019-11-28 12:44:30",
                                       "end_time": "2019-11-28 12:45:04",
                                       "task_description": null,
                                       "total_hours": "0",
                                       "total_minutes": "1"
                                     }]

                                },
                               {
                                 "project_name": "Buck",
                                 "project_id": "1",
                                 "image_name": null,
                                 "task_name": "task22",
                                 "description" : "xsgfdhx",
                                 "id": "8",
                                 "completed": "1",
                                 "time_details": []
                               }
                             ]
                        }
                  b) if auth-key is incorrect

                     {
                       "success":0,
                       "status": 401,
                       "msg": "Unauthorized Access! "
                     }
                  
</pre>
3) **User Project List**
  <pre>
  SERVER_URI 	: 	http://www.brightlightventures.com/timetracker/index.php/api/task/projects

  METHOD 	: 	POST

REQUEST DATA 	: 	{  
 			   "userid":"3"
 			}
HEADERS : {
               "Authorization-Key" : //auth_key from login API
           }
RESPONSE        : 
                  a) On success
                      {
                       "success": 1,
                       "details": [
                                   {
                                   "project_name": "Sphere",
                                   "id": "1",
                                   "color_code": "",
                                   "image_name": "",
                                   "modules": [
                                            {
                                             "id": "2",
                                             "name": "zsgsdfgh"
                                            },
                                            {
                                             "id": "3",
                                             "name": "aaaaa"
                                           }
                                       ]
                                    }
                                ],
                       "default_module": [
                                 {
                                   "id": "1",
                                   "name": "General"
                                }
                        ]
                       }
</pre>
4) **Create Task**
<pre>
  SERVER_URI 	: 	http://www.brightlightventures.com/timetracker/index.php/api/task/create_edit

  METHOD 	: 	POST

REQUEST DATA FOR CREATE	:  {
 			      "userid": 1,
                              "task_name": "DB design",
                              "task_desc": "Design users table",
                              "project_id": 1,
                              "project_module":2, //module id
                              "time_range":[{"date":"2019-12-08","start":"2019-12-08 08:59 ","end":"2019-12-08 10:49","task_description":"xxxx"},{"date":"2019-12-09","start":"2019-12-09 08:59 ","end":"2019-12-09 10:49","task_description":"abcd"}]
                   }

REQUEST DATA FOR EDIT:  {
 			      "userid": 1,
                              "task_id":1,
                              "task_name": "DB design",
                              "task_desc": "Design users table",
                              "project_id": 1,
                              "project_module":2, //module id
                              "time_range":[{"table_id":"12","date":"2019-12-08","start":"2019-12-08 08:59 ","end":"2019-12-08 10:49","task_description":"xxxx"},{"date":"2019-12-09","start":"2019-12-09 08:59 ","end":"2019-12-09 10:49","task_description":"abcd"}],
                              "deleted_time_range":[20,21]
                   }
HEADERS : {
               "Authorization-Key" : //auth_key from login API
           }

RESPONSE        : 
                  a) On Success

                     {
                      "success": 1,
                     "task_id": 61,
                     "msg": "Task Added Successfully!"
                     }
                  b) If Parameters are missing
                     {
                      "success": 0,
                      "msg": "Parameters error!"
                     }
                  c) If due to any errors ,task is not added
                     {
                      "success": 0,
                      "msg": "Failed to add task!"
                     }
                  d) if auth-key is incorrect

                     {
                       "success":0,
                       "status": 401,
                       "msg": "Unauthorized Access! "
                     }
      
</pre>
5) **Start Timer**
<pre>
  SERVER_URI 	: 	http://www.brightlightventures.com/timetracker/index.php/api/task/start_timer

  METHOD 	: 	POST

REQUEST DATA FOR START TASK:  {
 			      "userid": "1",
                              "type": "task",
                              "task_id": "1"
                            }

REQUEST DATA FOR START LOGIN:  {
 			      "userid": 1,
                              "type":"login",
                              "start_time":"2020-01-13 09:30:00"
                             }
HEADERS : {
               "Authorization-Key" : //auth_key from login API
           }

RESPONSE        : 
                  a) On Success

                     {
                      "success": 1,
                     "msg": "Timer started Successfully."
                     }
                  b) If Parameters are missing or incorrect
                     {
                      "success": 0,
                      "msg": "Parameters error!"
                     }
                  c) If due to any errors ,timer is not added
                     {
                      "success": 0,
                      "msg": "Something went wrong."
                     }
                  d) if auth-key is incorrect

                     {
                       "success":0,
                       "status": 401,
                       "msg": "Unauthorized Access! "
                     }
</pre>
6) **Stop Timer**
<pre>
  SERVER_URI 	: 	http://www.brightlightventures.com/timetracker/index.php/api/task/stop_timer

  METHOD 	: 	POST

REQUEST DATA FOR START TASK:  {
 			      "userid": "1",
                              "type": "task",
                              "task_id": "1"
                            }

REQUEST DATA to LOG out for the day:  {
 			      "userid": 1,
                              "type":"login"
                             }
HEADERS : {
               "Authorization-Key" : //auth_key from login API
           }

RESPONSE        : 
                  a) On Success

                     {
                      "success": 1,
                     "msg": "Timer stopped Successfully."
                     }
                  b) If Parameters are missing or incorrect
                     {
                      "success": 0,
                      "msg": "Parameters error!"
                     }
                  c) If due to any errors ,timer is not added
                     {
                      "success": 0,
                      "msg": "Something went wrong."
                     }
                  d) if auth-key is incorrect

                     {
                       "success":0,
                       "status": 401,
                       "msg": "Unauthorized Access! "
                     }
 </pre>
7) **Login Details List**
<pre>
  SERVER_URI 	: 	http://www.brightlightventures.com/timetracker/index.php/api/login/details

  METHOD 	: 	POST

REQUEST DATA:              {
 			      "userid": "1",
                              "page_no": "1"
                            } 
HEADERS : {
               "Authorization-Key" : //auth_key from login API
           }
RESPONSE :     a) ON SUCCESS
                 {
                   "success": 1,
                   "details": [
                    {
                       "task_date": "2019-12-11",
                       "start_time": "2019-12-11 06:14:55",
                       "end_time": "2019-12-11 11:07:48"
                    },
                    {
                        "task_date": "2019-12-10",
                        "start_time": "2019-12-10 04:53:52",
                        "end_time": "2019-12-10 18:53:52"
                    }
                  ]  

                b) if auth-key is incorrect

                     {
                       "success":0,
                       "status": 401,
                       "msg": "Unauthorized Access! "
                     } 
                 c) Userid parameter not sent
                    {
                      "success": 0,
                      "msg": "Userid is required!"
                    }
 </pre>
8) **Change Password**
<pre>
  SERVER_URI 	: 	http://www.brightlightventures.com/timetracker/index.php/api/user/changepassword

  METHOD 	: 	POST

REQUEST DATA:              {
 			      "userid": "1",
                              "old_password": "xxxx",
                              "new_password": "abcd",
                            } 
HEADERS : {
               "Authorization-Key" : //auth_key from login API
           }
RESPONSE :     a) ON SUCCESS
                 {
                   "success": 1,
                   "msg": "Password updated successfully!"
                 } 

                b) if auth-key is incorrect

                     {
                       "success":0,
                       "status": 401,
                       "msg": "Unauthorized Access! "
                     } 
                 c) Parameters not sent properly
                   {
                     "success": 0,
                    "msg": "Fields are invalid!"
                   }
                 d) If old password is incorrect
                  {
                    "success": 0,
                    "msg": "Invalid Old Password!"
                  } 
</pre>
9) **Send OTP**
<pre>
  SERVER_URI 	: 	http://www.brightlightventures.com/timetracker/index.php/api/user/send_otp       

  METHOD 	: 	POST

REQUEST DATA:              {
 			      "email": "test@printgreener.com"
                            } 

RESPONSE :     a) ON SUCCESS
                 {
                  "success": 1,
                  "msg": "OTP sent"
                }

                b) If email sending fails
                     {
                      "success": 0,
                      "msg": "OTP not sent"
                     }
                 c) If email id doesn't exist
                   {
                      "success": 0,
                      "msg": "Invalid Email!"
                   }
</pre>
10) **Validate OTP**
<pre>
  SERVER_URI 	: 	http://www.brightlightventures.com/timetracker/index.php/api/user/validate_otp      

  METHOD 	: 	POST

REQUEST DATA:              {
 			      "email": "test@printgreener.com",
                              "otp" : "12234"
                            } 

RESPONSE :     a) ON SUCCESS
                 {
                  "success": 1,
                  "msg": "Valid OTP"
                }

                b) If otp is incorrect
                     {
                      "success": 0,
                      "msg": "Invalid OTP"
                     }
                 c) If fields are not sent properly
                   {
                      "success": 0,
                      "msg": "Fields are invalid!"
                   }
</pre>
11) **Reset Password**
<pre>
  SERVER_URI 	: 	http://www.brightlightventures.com/timetracker/index.php/api/user/resetpassword

  METHOD 	: 	POST

REQUEST DATA:              {
 			      "email": "test@printgreener.com",
                              "new_password" : "12234"
                            } 

RESPONSE :     a) ON SUCCESS
                 {
                  "success": 1,
                  "msg": "Password updated successfully!"
                }

                b) ON error
                     {
                      "success": 0,
                      "msg": "Password update failed!"
                     }
                 c) If fields are not sent properly
                   {
                      "success": 0,
                      "msg": "Fields are invalid!"
                   }
</pre>
12) **Update Time for Task and login**
<pre>
  SERVER_URI 	: 	http://www.brightlightventures.com/timetracker/index.php/api/task/update_time

  METHOD 	: 	POST

REQUEST DATA for login end:              
                           {
 			      "userid": "3",
                              "type" : "login",
                              "date" : "2019-12-30",
                              "time" : "6.30 PM",
                            }
Request for task update time:
                           {
 			      "userid": "3",
                              "task_id":"57",
                              "type" : "task",
                              "date" : "2019-12-30",
                              "time" : "6.30 PM",
                            }
RESPONSE : 
                 a) ON success
                     {
                      "success": 1,
                      "msg": "Timer stopped Successfully."
                    }
                b) On Failure
                   {
                      "success": 1,
                      "msg": "Timer stopped Successfully."
                   }
                c) On params error
                   {
                     "success": 0,
                     "msg": "Parameters error!"
                   }

</pre>