FROM node:16
WORKDIR /app
COPY . /app/
RUN npm install
RUN npx rimraf build/ && npm run build
EXPOSE 3000
CMD ["node", "./build/bin/www"]