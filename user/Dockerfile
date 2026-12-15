FROM node:20
RUN mkdir /app
COPY *.js .
COPY package.json .
RUN npm install 
ENV MONGO="true"
    REDIS_URL='redis://redis:6379' \
    MONGO_URL="mongodb://mongodb:27017/users"
CMD ["node","server.js"]