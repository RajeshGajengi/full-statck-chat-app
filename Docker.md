Local Deployment in EC2:
1. in frontend folder :
```
npm install
npm run build
```
make sure dist folder is created in frontend.

2. then go to backend or root directory.
```
npm install
npm run starte
```
make sure .env file configured correctly. 
```
MONGODB_URI=
PORT=5001
JWT_SECRET=mysecretkey
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

NODE_ENV=production
```

Docker Steps:
```
docker build -t my-node-app:v1 .
```

```
docker run -d \
  --name node-app \
  -p 3000:5001 \
  --env-file .env \
  my-node-app:v1
```
Make sure while running above command you should be in directory where .env file is located.
