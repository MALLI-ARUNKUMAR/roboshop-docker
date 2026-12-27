FROM node:20.20.2-alpine3.22 As builder
WORKDIR /app
COPY *.js .
COPY package.json .
RUN npm install 
 
#ENV REDIS_URL='redis://redis:6379' \
    #MONGO_URL="mongodb://mongodb:27017/users"
#CMD ["node","server.js"]

FROM node:20.20.2-alpine3.22
WORKDIR /app
EXPOSE 8080
COPY --from=builder /app  .

RUN addgroup -S roboshop && adduser -S roboshop -G roboshop
USER roboshop
ENTRYPOINT ["node"]
CMD ["server.js"]



