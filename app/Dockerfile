# Build stage
FROM public.ecr.aws/docker/library/node:24-alpine AS build
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm ci --only=production

# Production stage
FROM public.ecr.aws/docker/library/node:24-alpine
WORKDIR /usr/src/app
COPY --from=build /usr/src/app/node_modules ./node_modules
COPY . .
EXPOSE 3000
USER node
CMD [ "node", "index.js" ]
