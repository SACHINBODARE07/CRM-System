🧾 CRM System API

This is the backend API for a CRM Ticket System built with the MERN stack from scratch.

It includes User Authentication, Password Reset, Ticket Management, and Token Handling using industry-standard best practices.

🚀 How to Use
git clone <your-repository-url>
cd <project-folder>
npm install
npm start


Note:
Make sure you have nodemon installed globally, or install it locally as a dev dependency.

📌 API Resources
👤 User API Resources

All User routes follow:

/v1/user/

#	Route	Method	Progress	Private	Description
1	/v1/user/	GET	Done	Yes	Get logged-in user's information
2	/v1/user/	POST	Done	No	Create a new user
3	/v1/user/login	POST	Done	No	Authenticate user & return JWT tokens
4	/v1/user/reset-password	POST	Done	No	Verify email & send reset pin
5	/v1/user/reset-password	PUT	Done	No	Update with new password
6	/v1/user/logout	DELETE	Done	Yes	Log out user & remove access token
7	/v1/user/authorize	GET	Done	Yes	Verify access token
🎫 Ticket API Resources

All Ticket routes follow:

/v1/ticket/

#	Route	Method	Progress	Private	Description
1	/v1/ticket	GET	Done	Yes	Get all tickets for logged-in user
2	/v1/ticket/:id	GET	Done	Yes	Get details of a single ticket
3	/v1/ticket	POST	Done	Yes	Create a new ticket
4	/v1/ticket/:id	PUT	Done	Yes	Add a reply/update to a ticket
5	/v1/ticket/close-ticket/:id	PUT	Done	Yes	Close a ticket
6	/v1/ticket/:id	DELETE	Done	Yes	Delete a ticket
🔄 Refresh Token API

All Refresh Token routes follow:

/v1/token/

#	Route	Method	Progress	Private	Description
1	/v1/token	GET	Done	No	Generate a new Access Token using Refresh Token
✨ Created By
Sachin Shankar Bodare

🌐 Portfolio: www.example.com

💼 LinkedIn: https://www.linkedin.com/in/sachinbodare

🐙 GitHub: https://github.com/sachinbodare

📧 Email: sachinbodare2@gmail.com