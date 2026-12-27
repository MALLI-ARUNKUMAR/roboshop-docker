FROM node:20.20.2-alpine3.22 As builder
WORKDIR /app 
COPY *.js .
COPY package.json .
RUN npm install
#ENV REDIS_HOST=redis \
   # CATALOGUE_HOST=catalogue \
    #CATALOGUE_PORT=8080 
#CMD ["node","server.js"]

FROM node:20.20.2-alpine3.22
WORKDIR /app
EXPOSE 8080
COPY --from=builder /app  .
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop
USER roboshop
ENTRYPOINT ["node"]
CMD ["server.js"]
