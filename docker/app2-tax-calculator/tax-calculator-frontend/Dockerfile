FROM node:24-slim AS build
WORKDIR /app
<<<<<<< HEAD
COPY package*.json ./ 
RUN npm install
COPY  . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

 
=======
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build 

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE  80
>>>>>>> 00dafeec0b722463fe6bb98375a5074033cd3ea8
