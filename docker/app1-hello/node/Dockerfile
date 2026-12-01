FROM node:24-slim
WORKDIR /app
<<<<<<< HEAD
COPY package*.json ./ 
RUN npm install --production
COPY  . .
EXPOSE 3000
CMD [ "node" , "app.js" ]
=======
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "app.js"]
>>>>>>> 00dafeec0b722463fe6bb98375a5074033cd3ea8
