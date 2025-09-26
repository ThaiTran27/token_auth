# token_auth
1. npm install
2. node app.js
## test với postman và mongoDB
a. go to profile
3. GET: http://localhost:3000/api/auth/profile
![alt](./token_auth/public/img/image.png)
b. go to register
4. POST: http://localhost:3000/api/auth/register
![alt](./token_auth/public/img/image%20copy.png)
Database:
![alt](./token_auth/public/img/image%20copy%202.png)
c. login:
5. POST: http://localhost:3000/api/auth/login
![alt](./token_auth/public/img/image%20copy%203.png)
Copy token to acces resource later.
d. Go to profile with token:
6. GET: http://localhost:3000/api/auth/profile
![alt](./token_auth/public/img/image%20copy%204.png)

Question: Modify code to make token expried?
Cài thời gian cho Token tồn tại trong 30s:
![alt](./token_auth/public/img/image%20copy%205.png)
Khi hết 30s chạy lại thì sẽ thông báo:
![alt](./token_auth/public/img/image%20copy%206.png)