FROM node:20
RUN mkdir /app 
COPY *.js .
COPY package.json .
RUN npm install
ENV REDIS_HOST=redis \
    CATALOGUE_HOST=catalogue 
CMD ["node","server.js"]
