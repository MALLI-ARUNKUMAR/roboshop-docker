FROM node:20
RUN mkdir /app 
COPY *.js .
COPY package.json .
RUN npm install
ENV REDIS_HOST=redis \
    REDIS_URL=CATALOGUE_HOST=catalogue \
    MONGO_URL=CATALOGUE_PORT=8080
CMD ["node","server.js"]
