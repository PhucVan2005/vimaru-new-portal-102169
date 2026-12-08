FROM node:20-alpine
WORKDIR /app

# Copy package truoc de tan dung cache layer khi chi sua code
COPY package*.json ./
RUN npm ci --omit=dev

COPY . .

ENV NODE_ENV=production
EXPOSE 5000
CMD ["node", "src/app.js"]
