FROM node:18-alpine

WORKDIR /src

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 8000 9464

CMD ["npm", "start"]