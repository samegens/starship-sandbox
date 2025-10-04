FROM ubuntu:24.04

# Avoid prompts from apt
ENV DEBIAN_FRONTEND=noninteractive

# Install basic tools and starship
RUN apt-get update && apt-get install -y \
    curl \
    git \
    wget \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Install starship
RUN curl -sS https://starship.rs/install.sh | sh -s -- -y

# Set up bash to use starship
RUN echo 'eval "$(starship init bash)"' >> /root/.bashrc && \
    echo 'eval "$(starship init bash)"' >> /home/ubuntu/.bashrc

# Create workspace directory
WORKDIR /workspace

# Keep container running
CMD ["sleep", "infinity"]
