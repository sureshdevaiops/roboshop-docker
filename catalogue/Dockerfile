FROM node:24.23.0
# it create app directory and move inside app
EXPOSE 8080
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install
ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
# in docker names we can use as dns purpose by default
CMD ["node", "server.js"]