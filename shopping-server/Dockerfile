FROM node:16
WORKDIR /app
COPY package*.json /app/
RUN npm install
RUN npx rimraf build/ && npm run build
COPY . /app/
EXPOSE 3000
CMD ["node", "./build/bin/www"]