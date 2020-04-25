1. Install nexus3
2. Create Blob
3. Add a nexus npmuser, and give it admin role
3. Go to Security -> Realms -> npm Bear Token Realm
4. On the client side, run below command:
  1) change package.json, add registry
     {
  "name": "npm-app1",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
   **"publishConfig": {**
    **"registry": "http://localhost:8081/repository/npm-private/"**
  **},**
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
~     

  2) Add a login user
    admin@Admins-MacBook-Pro-7:~/git/upload-npm/npm-app1$ npm adduser --registry=http://localhost:8081/repository/npm-private/
Username: npmuser
Password:
Email: (this IS public) npmuser@gmail.com
Logged in as npmuser on http://localhost:8081/repository/npm-private/.
  3) npm publish