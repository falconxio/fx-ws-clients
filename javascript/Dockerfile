# syntax=docker/dockerfile:1
FROM node:20-alpine
WORKDIR /app
COPY package.json ./
# ws and crypto-js are required by ws_client.js but not declared in package.json
RUN npm install --omit=dev ws@8 crypto-js@4
COPY ws_client.js ./
USER node
CMD ["node", "ws_client.js"]
