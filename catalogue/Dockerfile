FROM node:20.20.2-alpine3.22
RUN mkdir /app 
COPY package.json .
COPY *.js .
RUN npm install 
ENV MONGO="true" \
    MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD ["node","server.js"]





# FROM node:20
# RUN mkdir /app 
# COPY package.json .
# COPY *.js .
# RUN npm install 
# ENV MONGO="true" \
#     MONGO_URL="mongodb://mongodb:27017/catalogue"
# CMD ["node","server.js"]