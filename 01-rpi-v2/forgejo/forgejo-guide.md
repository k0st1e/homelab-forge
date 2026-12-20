## Forgejo Setup

- At `~` a directory named `forgejo-pi/` contains `forgejo/` and [`docker-compose.yml`](./forge/docker-compose.yml).

- Below, the `.yml` file is written with comments for more information.

    ```yaml
    networks:
    forgejo:
        external: false # Compose creates the network.

    services:
    server:
        image: codeberg.org/forgejo/forgejo:17
        container_name: forgejo
        environment:
        - USER_UID=1000 # User ID is same as Pi user - Forgejo can use ./forgejo.
        - USER_GID=1000 # Group ID is same as Pi user.
        restart: always
        networks: 
        - forgejo # Connects the container to the network.
        volumes:
        - ./forgejo:/data
        - /etc/localtime:/etc/localtime:ro
        ports:
        - '3001:3000' # Forgejo's web interface
        - '222:22' # SSH
    ```

## Forgejo Runner Setup and Actions

### 1. Installation with Docker, and DinD (Docker-in-Docker)

- The runner needs to sometimes perform actions such as creating a container. Rather than giving it direct access to the Pi's docker daemon we will do the DinD (Docker in Docker) approach.

- But why DinD? See an example of how Woodpecker CI, is directly using the docker.sock to perform actions. With DinD this will not be the case.

    ```yaml
    # This makes docker available to be used by Testcontainers for example.
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    ```
    
- A directory named `forgejo-runner-pi/` lives at `~` with sub-directories of `data/.cache/`.
- Below the []`docker-compose.yml`](./runner/docker-compose.yml) is written with comments for more information.

    ```yaml
    services:
    
    docker-in-docker:
    
        # Latest DinD image fails with the runner. It doesn't let the runner pull images. So I pinned it to 28.
        image: docker:28-dind
        container_name: 'docker_dind'
        
        # DinD is privileged.
        privileged: 'true'
        
        # This is the DinD daemon not the Pi's Docker daemon.
        # `-H` where the daemon listens for commands. 
        # `0.0.0.0` on every network interface.
        # `2375` Docker's standard unencrypted port.
        # `unix:///var/run/docker.sock` is needed as Testcontainers listens to this.
        # `--tls=false` No encryption, no client certificates.
        # `--insecure-registry` the DinD daemon tries HTTPS by default and our Forgejo isn't.
        command: ['dockerd', '-H', 'tcp://0.0.0.0:2375', '-H', 'unix:///var/run/docker.sock', '--tls=false',
        '--insecure-registry=100.87.71.109:3001']
        restart: 'unless-stopped'

    # Forgejo Runner Service.
    runner:
        image: 'data.forgejo.org/forgejo/runner:13'
        
        # Find DinD by name.
        links:
        - docker-in-docker
        
        depends_on:
        docker-in-docker:
            condition: service_started
        
        container_name: 'runner'
        
        # Tells any client which daemon to talk to.
        # Here it is the DinD service on port 2375 not the Pi.
        environment:
        DOCKER_HOST: tcp://docker-in-docker:2375
        
        # User(runner) without root privileges, but with access to `./data`.
        user: 1000:1000
        
        volumes:
        - ./data:/data
        
        restart: 'unless-stopped'
        
        # Starts the runner daemon with `runner-config.yml` from `./data`.
        command: 'forgejo-runner daemon --config runner-config.yml'
    ```
    
- The generation of the default configuration file needs to be generated for the Forgejo Runner. It gets stored inside the `data/` directory.

    ```bash
    docker run --rm data.forgejo.org/forgejo/runner:13 \
    forgejo-runner generate-config > data/runner-config.yml
    ```
    
### 2. Registering the Runner

There are various ways to register a runner.

- A system administrator can create a runner at `/admin/actions/runners`.
- A user owning their repos can register at `/user/settings/actions/runners`.
- There are more ways.

<figure>
  <img src="./screenshots/01-registering-runner.png" width="1000">
  <figcaption>Figure 1. Registering a new runner – Admin panel.</figcaption>
</figure>

- Using the UUID, and the token, we register the runner in `runner-config.yml`. See below for before and after.

<figure>
  <img src="./screenshots/02-default-runner-config.png" width="1000">
  <figcaption>Figure 2. Default runner-config.yml file.</figcaption>
</figure>

<br>

<figure>
  <img src="./screenshots/03-runner-config-with-registration.png" width="1000">
  <figcaption>Figure 3. Edited runner-config.yml file – Registration complete.</figcaption>
</figure>

### 3. Configuring the Runner

- When we write a `runs-on` field for a job, Forgejo evaluates which Forgejo runner instance is capable of running that job.
- We need to configure the runner with labels inside the configuration file.
- The labels are configured with the syntax of: `<label-name>:<label-type>://<default-image>`.
- After defining labels we can now use them with `runs-on`.

<figure>
  <img src="./screenshots/04-adding-runner-labels.png" width="1000">
  <figcaption>Figure 4. Three labels – java-temurin-17, docker-cli, and node-lts.</figcaption>
</figure>

- The runner itself runs with DinD not the Pi's docker daemon. As such, when job containers are created, by default they cannot use docker commands so we somehow need to overcome this.
- The solution is to append `host` to the `network`. This means the job's host (a job running) its parent, is the DinD.

<figure>
  <img src="./screenshots/05-jobs-need-dind-host.png" width="1000">
  <figcaption>Figure 5. network: host refers to the job's host, its parent.</figcaption>
</figure>

- Also each job container needs the DOCKER_HOST environment. Docker commands will know to call DinD.

<figure>
  <img src="./screenshots/06-jobs-need-the-address-of-dind.png" width="1000">
  <figcaption>Figure 6. DOCKER_HOST the address so job containers get to call DinD.</figcaption>
</figure>

- Installation, registration, and configuration of the runner is now complete. Three (3) labels and the job containers work with DinD. The runner is now idle.

<figure>
  <img src="./screenshots/07-runner-registered-in-forgejo.png" width="1000">
  <figcaption>Figure 7. Idle runner with three labels.</figcaption>
</figure>

### 4. Forgejo Actions

#### a. Testing a Java Application

- Here is an example of an app being tested. We use the `node-24 label`. `node-24` offers `git` and `JS`.

  ```yaml
  # Authorization Server Pipeline
  # `node-24` is a runner label for node:24-bookworm (Node + git for the JS actions).
  on:
    push:
      branches:
        - master
      paths:
        - 'oauth2-authorization-server/**'
        - '.forgejo/workflows/authorization-server.yaml'

  jobs:
    test:
      runs-on: node-24
      steps:
        - name: Checkout code
          uses: actions/checkout@v7
          
        - name: Set up JDK 17
          uses: actions/setup-java@v6
          with:
            distribution: temurin
            java-version: '17'
            
        - name: Test
          working-directory: oauth2-authorization-server
          run: ./mvnw -B verify
  ```

#### b. Pushing Packages to Forgejo

- We need to create a token in our locally hosted Forgejo instance as seen below.

<figure>
  <img src="./screenshots/08-packages-token-local.png" width="1000">
  <figcaption>Figure 8. Creating a token in Forgejo → Profile Avatar/Settings/Applications/New access token.</figcaption>
</figure>

- After creating the token we put it in the repository as a secret.

<figure>
  <img src="./screenshots/09-packages-token-forgejo-repo-secret.png" width="1000">
  <figcaption>Figure 9. Adding a secret (token) to a repository in Forgejo – PACKAGES_TOKEN.</figcaption>
</figure>

The job as seen below in the `.yaml` file runs after the `test` job hence the `needs: test`. It uses the `docker-cli` runner flag.

The `Get the code.` installs `git`, clones and checks out the code. We can see a script after `|`. The pipe signifies that it is a literal block of script.

At the last step (Build packages and push) there's a small hack going on. We use a Buildkit config and specify that `http = true` otherwise it will fail. This is needed as our Forgejo local registry is not HTTPS.

We then use the `$REGISTRY_TOKEN` which is the `PACKAGES_TOKEN` from before to do `docker login`. 

Lastly, using `docker buildx`, we use the Buildkit config and build both for `linux/amd64` and `linux/arm64`.

  ```yaml
  # Previous job. Omitted.
  
  publish:
    needs: test
    runs-on: docker-cli
    steps:
      - name: Get the code.
        # Need `git`.
        run: |
          apk add --no-cache git
          git clone ${{ forgejo.server_url }}/${{ forgejo.repository }}.git .
          git checkout ${{ forgejo.sha }}

      - name: Build packages and push.
        env:
          REGISTRY_TOKEN: ${{ secrets.PACKAGES_TOKEN }}
        # Buildkit config to work with plain HTTP for self-hosted Forgejo registry.
        run: |
          printf '[registry."100.87.71.109:3001"]\n  http = true\n' > buildkitd.toml
          echo "$REGISTRY_TOKEN" | docker login 100.87.71.109:3001 -u k0st1e --password-stdin
          docker buildx create --name multiarch --driver docker-container --buildkitd-config buildkitd.toml --use
          docker buildx build --platform linux/amd64,linux/arm64 -t 100.87.71.109:3001/k0st1e/resource-server:latest --push oauth2-resource-server
          docker buildx rm multiarch
  ```

#### c. Adding Codeberg to also Push Packages there

- Two (2) tokens needed:
  - A token to push code from my laptop token is needed as my Codeberg is setup with 2FA.
  - Additionally, a packages token is needed for our pipeline with `w/r` rights to be able to publish the packages to the repository.

- Creating the tokens in Codeberg is similar to Forgejo.

<figure>
  <img src="./screenshots/10-codeberg-push-and-package-tokens.png" width="1000">
  <figcaption>Figure 10. Creating a token in Codeberg → Profile Avatar/Settings/Applications/New access token.</figcaption>
</figure>

- The two (2) tokens are now ready. The `pi-ci-packages` token is added to the repository as a secret.

- Following, the `yaml` lines that have changed are explained with comments.

  ```yaml
  # ...

  publish:
    needs: test
    runs-on: docker-cli
    steps:
      - name: Get the code.
        run: |
          apk add --no-cache git
          git clone ${{ forgejo.server_url }}/${{ forgejo.repository }}.git .
          git checkout ${{ forgejo.sha }}

      - name: Build packages and push.
        env:
          REGISTRY_TOKEN: ${{ secrets.PACKAGES_TOKEN }}
            
          # Add the `PACKAGES_TOKEN_REMOTE` in `env`.
          REMOTE_TOKEN: ${{ secrets.PACKAGES_TOKEN_REMOTE }}
  
        run: |
          printf '[registry."100.87.71.109:3001"]\n  http = true\n' > buildkitd.toml
          echo "$REGISTRY_TOKEN" | docker login 100.87.71.109:3001 -u k0st1e --password-stdin
            
          # Extra login to Codeberg using the `$REMOTE_TOKEN`.
          echo "$REMOTE_TOKEN" | docker login codeberg.org -u k0st1e --password-stdin
            
          docker buildx create --name multiarch --driver docker-container --buildkitd-config buildkitd.toml --use        
          
          # The `buildx build` changes to accomodate Codeberg as well.
          docker buildx build --platform linux/amd64,linux/arm64 \
            -t 100.87.71.109:3001/k0st1e/authorization-server:latest \
            -t codeberg.org/k0st1e/authorization-server:latest \
            --push oauth2-authorization-server
          docker buildx rm multiarch
  ```

#### d. Packages, Compose File, and Dockerfile

- Uploaded packages/images might not be linked automatically when uploaded. See for manual fix.

<figure>
  <img src="./screenshots/11-linking-package-to-repo.png" width="1000">
  <figcaption>Figure 11. Linking a package to a repository – Forgejo example.</figcaption>
</figure>

- A repository also needs packages to be enabled for others to see. See Codeberg example.

<figure>
  <img src="./screenshots/12-enabling-packages-in-repo.png" width="1000">
  <figcaption>Figure 12. Enabling the packages to show for a repository – Codeberg example.</figcaption>
</figure>

- Codeberg packages in a `docker-compose.yml` file are written as seen below.

  ```yaml
  # Omitted code...
  authorization-server:
    image: codeberg.org/k0st1e/authorization-server:latest
      
  # Omitted code...
    
  resource-server:
    image: codeberg.org/k0st1e/resource-server:latest
      
  # Omitted code...
  ```
  
- Why a multi-stage Dockerfile?
- In my previous setup (Woodpecker CI), the JAR was present after the testing job. With Forgejo this is not the case.
- Stage 1 skips the tests and afterwards in Stage 2 we build the runtime image.

  ```dockerfile
  # Stage 1: build the JAR natively on the build machine
  FROM --platform=$BUILDPLATFORM eclipse-temurin:17-jdk AS build
  WORKDIR /app
  COPY .mvn .mvn
  COPY mvnw pom.xml ./
  COPY src src
  # Tests already ran in the test job
  RUN ./mvnw -B package -DskipTests

  # Stage 2: runtime image, built for each target platform
  FROM eclipse-temurin:17-jre
  COPY --from=build /app/target/*.jar app.jar
  ENTRYPOINT ["java","-jar","/app.jar"]
  ```
