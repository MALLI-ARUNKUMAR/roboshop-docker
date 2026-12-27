FROM maven:3.9.14 As builder
EXPOSE 8080
WORKDIR /app 
COPY src ./src
COPY pom.xml .
RUN mvn clean package && \
    mv target/shipping-1.0.jar shipping.jar 
#ENV CART_ENDPOINT=cart:8080 \
    #DB_HOST=mysql
#CMD ["java", "-jar","shipping.jar"]

FROM eclipse-temurin:17-jre-alpine
EXPOSE 8080
WORKDIR /app
COPY --from=builder /app/shipping.jar .
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop
USER roboshop
ENTRYPOINT ["java", "-jar","shipping.jar"]


