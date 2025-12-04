FROM --platform=linux/amd64 python:3.10-slim

# System dependencies
RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install git -y

# Install requirements
COPY requirements.txt /
RUN pip3 install --no-cache-dir -r requirements.txt

# Install Fondant
# This is split from other requirements to leverage caching
ARG FONDANT_VERSION=main
RUN pip3 install fondant[aws,azure,gcp]@git+https://github.com/ml6team/fondant@${FONDANT_VERSION}

# Set the working directory to the component folder
WORKDIR /component/src

# Copy over src-files
COPY src/ .

# Drop root privileges for runtime safety
RUN useradd --create-home --shell /bin/bash fondant_user && \
    chown -R fondant_user:fondant_user /component
USER fondant_user

ENTRYPOINT ["fondant", "execute", "main"]
