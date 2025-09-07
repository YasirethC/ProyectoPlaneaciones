FROM node:20-slim
WORKDIR /app
COPY package*.json ./
RUN npm install -g @angular/cli@19
RUN npm install
COPY . .
EXPOSE 4200
CMD ["ng", "serve", "--host", "0.0.0.0"]
