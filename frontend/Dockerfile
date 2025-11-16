FROM node:16-alpine

# Create app directory
WORKDIR /app

# Create node_modules directory with proper permissions
RUN mkdir -p node_modules && chown -R node:node /app

# Switch to node user
USER node

# Copy package files
COPY --chown=node:node package*.json ./

# Install dependencies
RUN npm install

# Copy source code
COPY --chown=node:node . .

# Expose port
EXPOSE 3000

# Start the application
CMD ["npm", "start"]
