# Run CloudForge locally with Minikube

This guide starts from a clean **Ubuntu 22.04, 24.04, or 26.04** PC. It uses
Minikube as the Kubernetes cluster where CloudForge deploys user applications. The
CloudForge dashboard, API, and C++ deployment controller run on the PC, not in
Minikube: this repository does not currently include Kubernetes manifests or
container images for those platform services.

The local setup is:

```text
Browser → React/Vite dashboard on the PC → Express API on the PC
                                             ├─ PostgreSQL container
                                             ├─ RabbitMQ container
                                             └─ C++ controller on the PC
                                                   ├─ Docker builds and pushes app images
                                                   └─ kubectl deploys apps to Minikube
```

Allow about 8 GB of available RAM, 4 CPU cores, 30 GB of free disk, and an
internet connection. Commands below are run in a terminal unless stated
otherwise. Windows and macOS users need the corresponding installation
instructions for their operating system; the Minikube networking details here
assume Ubuntu with the Docker driver.

## 1. Install the tools

Install Git and the C++17 build dependencies. PostgreSQL and RabbitMQ run as
Docker containers and do not need a C++ compiler; the CloudForge C++ controller
does:

```bash
sudo apt update
sudo apt install -y git curl ca-certificates build-essential cmake \
  nlohmann-json3-dev librabbitmq-dev
```

Install **Node.js 22 LTS** (22.12 or newer) from
[nodejs.org](https://nodejs.org/en/download). This provides both `node` and
`npm`. Check the installation:

```bash
node --version
npm --version
cmake --version
g++ --version
```

Confirm CMake is version 3.22 or newer and that `g++` prints its version.
`build-essential`, `librabbitmq-dev`, and `nlohmann-json3-dev` provide the
compiler and libraries needed to build the controller.

Install Docker Engine by following Docker's
[Ubuntu installation guide](https://docs.docker.com/engine/install/ubuntu/).
Include the Docker Compose plugin (`docker-compose-plugin`) during installation.
Enable and start Docker:

```bash
sudo systemctl enable --now docker
```

To use Docker without `sudo`, add your account to the `docker` group and then
log out and back in:

```bash
sudo usermod -aG docker "$USER"
```

Membership in the `docker` group grants root-equivalent access. After signing
back in, confirm `docker ps` works without `sudo`.

Verify Docker Compose is available:

```bash
docker compose version
```

Install `kubectl` using the
[Kubernetes instructions](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
and Minikube using the
[Minikube Linux instructions](https://minikube.sigs.k8s.io/docs/start/).
Check both:

```bash
kubectl version --client
minikube version
```

## 2. Get the project

Clone the repository (you need GitHub access if it is private), then enter it:

```bash
git clone https://github.com/eng-Marwen/CloudForge.git
cd CloudForge
```

If you already have a checkout, just open a terminal in its root directory.

## 3. Start Minikube

Start a local cluster with the Docker driver:

```bash
minikube start --driver=docker --cpus=4 --memory=6144 --disk-size=30g
```

If the PC has less memory, reduce `--memory` but leave enough for Ubuntu and
the other services. Wait for startup, then check the node and active context:

```bash
minikube status
kubectl config current-context
kubectl get nodes -o wide
minikube ip
```

The current context should be `minikube`. Create the namespace used by the
deployment controller:

```bash
kubectl create namespace cloudforge
```

If it already exists, Kubernetes reports that; continue with the next step.
Record the address printed by `minikube ip`; you will use it as
`K8S_NODE_IP`.

## 4. Start PostgreSQL and RabbitMQ

Start PostgreSQL and RabbitMQ from the repository's `postgresql&queue.yml`
Compose file. Run this from the project root and quote the filename because it
contains `&`:

```bash
docker compose -f 'postgresql&queue.yml' up -d
docker compose -f 'postgresql&queue.yml' ps
```

The Compose file publishes PostgreSQL on port 5432 and RabbitMQ on port 5672,
and stores their data in named Docker volumes. It also permits the local
development services to use the RabbitMQ `guest` account, which the C++
controller currently uses. These development credentials are not suitable for
a shared or production machine.

## 5. Configure and start the API

In the project root, copy the example environment file:

```bash
cp backend/.env.example backend/.env
```

Edit `backend/.env` and set at least these values:

```dotenv
PORT=5000
DATABASE_URL=postgresql://admin:admin123@localhost:5432/app_db?schema=public
JWT_SECRET=replace-with-a-long-random-secret
JWT_EXPIRES_IN=7d
RABBITMQ_URL=amqp://guest:guest@localhost:5672
```

Use your own long random value for `JWT_SECRET`; for example, run
`openssl rand -hex 32` and copy its output. Keep `.env` files private and do
not commit them.

In a terminal:

```bash
cd backend
npm install
npm run db:generate
npm run db:push
npm run dev
```

Leave this terminal running. In another terminal, confirm the API is healthy:

```bash
curl http://localhost:5000/api/health
```

The response should include `"status":"ok"`. If the API exits, check the
terminal output and make sure both database and RabbitMQ containers are
running.

## 6. Start the dashboard

In another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the Vite URL printed in the terminal, normally
[`http://localhost:5173`](http://localhost:5173). The Vite development server
proxies `/api` requests to the API on port `5000`.

## 7. Configure and start the deployment controller

The controller runs on the PC and uses its Docker client to build images and
its Minikube `kubectl` context to deploy them. First create its local
configuration:

```bash
cp core/.env.example core/.env
```

Edit `core/.env`:

```dotenv
DOCKERHUB_USERNAME=your-dockerhub-username
DOCKERHUB_TOKEN=your-dockerhub-access-token
DOCKERHUB_REPOSITORY=your-dockerhub-username/cloudforge-apps
K8S_CONTEXT=minikube
K8S_NAMESPACE=cloudforge
K8S_NODE_IP=<the-address-printed-by-minikube-ip>
```

Create a Docker Hub repository for the images. It must be **public** with the
current Kubernetes templates: the controller pushes images to Docker Hub, but
the generated Deployments do not configure a private-registry pull secret.
Use a Docker Hub access token with permission to push to that repository.
Never commit `core/.env` or share its token.

Build and run the controller from a separate terminal:

```bash
cd core
cmake -S . -B build
cmake --build build
cmake --build build --target run
```

Leave it running. It listens for deployment messages from the API through
RabbitMQ. Check that `K8S_CONTEXT` is exactly the context printed by
`kubectl config current-context`, and that `K8S_NODE_IP` is the current output
of `minikube ip`.

## 8. Deploy a test application

1. In the browser, register an account and sign in.
2. Add an application using a Git repository and branch that the PC can clone.
   The repository must contain exactly one `Dockerfile`.
3. Make sure that Dockerfile has an `EXPOSE` instruction for the port the
   application listens on, and that the application listens on `0.0.0.0`.
4. Submit the deployment. Watch the controller terminal for clone, build,
   push, and Kubernetes rollout progress.
5. Once the rollout succeeds, open the deployment URL shown in the dashboard.
   The URL uses the Minikube IP and the Kubernetes-assigned NodePort.

Useful cluster checks:

```bash
kubectl get pods,services -n cloudforge
kubectl get events -n cloudforge --sort-by=.lastTimestamp
```

## Troubleshooting

- **Minikube will not start:** Confirm Docker is running and usable by your
  account. Check that the PC has enough free memory, CPU, and disk.
- **API cannot connect to PostgreSQL:** Check `docker ps`, the database
  container logs with
  `docker compose -f 'postgresql&queue.yml' logs postgres`, and that the
  `DATABASE_URL` credentials/database match the container settings above.
- **API or controller cannot connect to RabbitMQ:** Check
  `docker compose -f 'postgresql&queue.yml' logs rabbitmq`; confirm its port
  is published on `127.0.0.1:5672` and the API URL includes `guest:guest`.
- **Controller cannot find Kubernetes:** Run `kubectl config current-context`
  and `kubectl get nodes`. Set `K8S_CONTEXT` to the current Minikube context.
- **Image pull or rollout fails:** Check that the Docker Hub repository is
  public, the token can push images, the Dockerfile exposes the correct port,
  and the app listens on `0.0.0.0`. Inspect a pod with
  `kubectl describe pod <pod-name> -n cloudforge`.
- **Deployment URL does not open:** Confirm the `K8S_NODE_IP` in `core/.env`
  matches the latest `minikube ip`, then check the Service NodePort with
  `kubectl get services -n cloudforge`. This guide assumes the Minikube node IP
  is reachable directly from the Ubuntu host.

## Stop and restart

Stop each foreground API, dashboard, and controller with `Ctrl+C`. Stop the
Compose services and Minikube without deleting their data:

```bash
docker compose -f 'postgresql&queue.yml' stop
minikube stop
```

On a later session, start them again with:

```bash
docker compose -f 'postgresql&queue.yml' up -d
minikube start
```

`minikube delete` removes the cluster, including its deployed applications.
The Compose file's named PostgreSQL and RabbitMQ volumes keep their data when
you stop or remove the containers. Do not pass `-v` to `docker compose down` if
you want to preserve it.