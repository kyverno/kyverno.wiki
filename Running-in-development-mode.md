## Running in a development environment

_Note: please refer to [DEVELOPMENT.md](https://github.com/kyverno/kyverno/blob/main/DEVELOPMENT.md) for 1.8+ development guidance._

This page contains:
- [Prerequisite](https://github.com/kyverno/kyverno/wiki/Running-in-development-mode#prerequisite)
- [Build and run Kyverno locally on a KinD cluster](https://github.com/kyverno/kyverno/wiki/Running-in-development-mode#build-and-run-kyverno-locally-on-a-kind-cluster)
- [Build and run Kyverno locally on a Minikube cluster](https://github.com/kyverno/kyverno/wiki/Running-in-development-mode#build-and-run-kyverno-locally-on-a-minikube-cluster)
- [Develop Kyverno CLI locally](https://github.com/kyverno/kyverno/wiki/Running-in-development-mode#develop-kyverno-cli-locally)
- [Running e2e tests](https://github.com/kyverno/kyverno/wiki/Running-in-development-mode#running-e2e-tests)
- [Upgrade Testing](https://github.com/kyverno/kyverno/wiki/Running-in-development-mode/#upgrade-testing)
- [Generating YAMLs](https://github.com/kyverno/kyverno/wiki/Running-in-development-mode#generating-yamls)
- [Generating API classes](https://github.com/kyverno/kyverno/wiki/Running-in-development-mode#generating-api-classes)
- [Troubleshooting](https://github.com/kyverno/kyverno/wiki/Running-in-development-mode#troubleshooting)


### Prerequisite
The only pre-requisite is that you need to have [Go](https://golang.org/) installed and set up correctly in your local development environment. Also, your Go version must be greater than `1.16` thus it is recommended to install the latest release. Here's a great set of resources that can help you set up Go development in your local environment.

* You can download the latest binary release of [Go](https://golang.org/) from [here](https://golang.org/dl/)
* https://learn.gopherguides.com/courses/preparing-your-environment-for-go-development
* If you're on a Windows machine, follow [this](https://learn.gopherguides.com/courses/preparing-your-environment-for-go-development/modules/setting-up-windows/)
* If you're on a Mac or Linux machine, follow [this](https://learn.gopherguides.com/courses/preparing-your-environment-for-go-development/modules/setting-up-mac-linux/)

### Build and run Kyverno locally on a KinD cluster
This section is contributed by @siddharthlal25, @shreemaan-abhishek.

#### Step 1:
Install KinD using the steps in [this](https://kind.sigs.k8s.io/docs/user/quick-start/#installation) link.
Create the KinD cluster locally using:
```
kind create cluster
```

#### Step 2:
Install kyverno using instructions mentioned in the [official documentation](https://kyverno.io/docs/installation/).

#### Step 3:
[Clone](https://github.com/kyverno/kyverno/wiki/Building#cloning) the codebase in your local machine. Be sure to checkout the prerequisites for cloning.

#### Step 4:
`cd` into the project's root using:
```
cd $GOPATH/src/github.com/kyverno/kyverno
```

#### Step 5:
Create the docker image of the local code using:
```
make docker-build-kyverno-local
```

Example Output:
```
=> [internal] load build definition from localDockerfile                                           0.0s
 => => transferring dockerfile: 41B                                                                0.0s
 => [internal] load .dockerignore                                                                  0.0s
 => => transferring context: 2B                                                                    0.0s
 => [internal] load build context                                                                  1.4s
 => => transferring context: 61.31MB                                                               1.4s
 => [1/2] ADD kyverno /kyverno                                                                     0.0s
 => [2/2] ADD ca-certificates.crt /etc/ssl/certs/                                                  0.1s
 => exporting to image                                                                             0.1s
 => => exporting layers                                                                            0.1s
 => => writing image sha256:b9cfffc6ca45d168d2927b13f2cf1b672d2da21197ea913db7e94fe325006502       0.0s
 => => naming to ghcr.io/kyverno/kyverno:v1.5.0-rc1-121-g497514fd                                  0.0s
```

Here, `ghcr.io/kyverno/kyverno:v1.5.0-rc1-121-g497514fd` is the name of the image that you will use in the next step.

#### Step 6:
Load the docker image in the KinD cluster using:
```
kind load docker-image <name of image> --name <name of cluster>
```

Note that the latest image tag varies across different releases. You'll get the name of the image as an output of Step 3.

#### Step 7:
Edit the deployment configuration of kyverno to always take the latest image for the kyverno container.
```
image: ghcr.io/kyverno/kyverno:1.6-dev-latest
imagePullPolicy: IfNotPresent
```
(Basically one needs to replace the version by latest and make sure that `imagePullPolicy` is set to `IfNotPresent`)

#### Step 8:
Now one can manually delete the pod to create a new pod, when the new pod is created the local latest image is loaded into the pod.

#### Step 9:
This step helps in verifying the proper loading of image.
This is the output for `Step3`:
```
CGO_ENABLED=0 GOOS=linux go build -o /home/slal/kyverno/cmd/kyverno/kyverno -tags disable_aws,disable_azure,disable_gcp -ldflags="-s -w -X github.com/kyverno/kyverno/pkg/version.BuildVersion=v1.4.3-rc2 -X github.com/kyverno/kyverno/pkg/version.BuildHash=main/0660db94bd7761346fff54bcbc6d10c0aa79eaf5 -X github.com/kyverno/kyverno/pkg/version.BuildTime=2021-09-22_03:21:27PM"
...
```
Make a note of the time mentioned.

Next, look into the logs of the pod running the kyverno application using:
```
kubectl logs <name of pod> -n kyverno
```
The output will be of this nature:
```
I0922 15:27:36.449349       1 version.go:17]  "msg"="Kyverno"  "Version"="v1.4.3-rc2"
I0922 15:27:36.449379       1 version.go:18]  "msg"="Kyverno"  "BuildHash"="main/0660db94bd7761346fff54bcbc6d10c0aa79eaf5"
I0922 15:27:36.449385       1 version.go:19]  "msg"="Kyverno"  "BuildTime"="2021-09-22_03:21:27PM"
I0922 15:27:36.449563       1 config.go:98] CreateClientConfig "msg"="Using in-cluster configuration"  
...
```
Match the `BuildTime` with the time mentioned while creation of image to verify the image loaded is correct.



### Build and run Kyverno locally on a Minikube cluster

To run the controller using a kubeconfig you should prepare TLS key/certificate pair for webhook, which will run on localhost, and explicitly provide these files with kubeconfig to the controller. There are two steps to this:

#### Step 1: Finding the Server IP
Before running the scripts and starting the controller you will need the `server_ip` where Kyverno will be running. This is the same as the IP of your host which you can find based on your OS:


##### For Ubuntu 
Simply run `hostname -I | cut -d' ' -f1` in your terminal and you should see the `server_ip` to use when running Kyverno locally.


#### Step 2: Running Kyverno

1. Run `sudo scripts/deploy-controller-debug.sh --serverIP=<server_IP>`. This script will generate TLS certificate for the webhook server and register the webhook configurations in the cluster. Also, it registers CustomResourceDefitions used in Kyverno.
2. Start the controller using the following command: 
```
go run ./cmd/kyverno/main.go --kubeconfig ~/.kube/config --serverIP=<server_IP>:<server_port>
```
You can use any free port for `<server_port>`. If you aren't sure which port is free try typing a random four digit number :P 

Note: once the certificate is created with `serverIP`, you don't need to re-run the script when restarting Kyverno.

### Develop Kyverno CLI locally

This section is contributed by @CIPHERTron.

"_The Kyverno Command Line Interface (CLI) is designed to validate and test policy behavior to resources prior to adding them to a cluster. The CLI can be used in CI/CD pipelines to assist with the resource authoring process to ensure they conform to standards prior to them being deployed._"

You can install and use the kyverno CLI using [`krew`](https://kyverno.io/docs/kyverno-cli/#install-via-krew), [`yay`](https://kyverno.io/docs/kyverno-cli/#install-via-aur-archlinux) or by directly [building it from source](https://kyverno.io/docs/kyverno-cli/#building-the-cli-from-source). In this section, we will show how to develop kyverno CLI locally. Basically, the usage remains the same except that here, you've to execute the Go package i.e. `cmd/cli/kubectl-kyverno/main.go` which essentially calls the kyverno CLI.


Let's say you've to run the `test` command to `validate` the [Disallow Latest Tag](https://kyverno.io/policies/best-practices/disallow_latest_tag/disallow_latest_tag/) policy.
To do this using the kyverno CLI, you run: <br>
```
kyverno test ../policies/best-practices/disallow_latest_tag
```

#### Steps to run Kyverno CLI:
1. Make sure you've cloned the fork of [`kyverno/kyverno`](https://github.com/kyverno/kyverno) and [`kyverno/policies`](https://github.com/kyverno/policies) in the same directory. Your workspace should be looking something like this:

```
/kyverno
    api
    charts
    cmd
    definitions
    docs...

/policies
    best-practices
    cert-manager
    other
    pod-security...
```

2. `cd` into `kyverno` directory _(which is your local fork of [`kyverno/kyverno`](https://github.com/kyverno/kyverno))_
3. Run the following command:

```
go run ./cmd/cli/kubectl-kyverno/main.go test ../policies/best-practices/disallow_latest_tag
```
4. Once execute the above command, you'll get an output as follows:
```
Executing disallow_latest_tag...
applying 1 policy to 1 resource... 
│───│─────────────────────│────────────────────│───────────│────────│
│ # │ POLICY              │ RULE               │ RESOURCE  │ RESULT │
│───│─────────────────────│────────────────────│───────────│────────│
│ 1 │ disallow-latest-tag │ require-image-tag  │ myapp-pod │ Pass   │
│ 2 │ disallow-latest-tag │ validate-image-tag │ myapp-pod │ Pass   │
│───│─────────────────────│────────────────────│───────────│────────│
```

### Running E2E Tests

The e2e tests that run when a PR is submitted use a Kind cluster. The tests use the Kyverno metrics endpoint to check if policies are deployed successfully. Hence, a connection to the Kyverno metrics service is required.

The `make test-e2e-local` command sets up the port forwarding, installs a role for test, and then executes the e2e tests. Details at:

    https://github.com/kyverno/kyverno/blob/main/Makefile#L239

**Note**: some tests require older cluster versions, and may fail with newer Kubernetes versions, as API types are deprecated and removed.

### Upgrade Testing

**Kubectl**

Below is an example for upgrade from `1.5.2` to dev.
1. Set tag in `config/install.yaml`
```yaml
        value: kyverno-svc
        image: ghcr.io/kyverno/kyverno:1.6-dev-latest
        imagePullPolicy: IfNotPresent
```
2. Build kyverno image and load to cluster
```bash
$ make docker-build-kyverno-local
$ kind load docker-image ghcr.io/kyverno/kyverno:1.6-dev-latest
```
3. Install Kyverno
```bash
kubectl create -f https://raw.githubusercontent.com/kyverno/kyverno/v1.5.2/definitions/release/install.yaml
```
4. Upgrade Kyverno
```bash
$ kubectl apply -f config/install.yaml
```
5. Check for changes

**Helm**

To make sure the upgrade is smooth for users, we can run a Helm upgrade test. Below is an example for upgrade from `1.5.2` to dev.
1. Set tag in `charts/kyverno/values.yaml`
```yaml
image:
  repository: ghcr.io/kyverno/kyverno
  # Defaults to appVersion in Chart.yaml if omitted
  tag: 1.6-dev-latest # replaced in e2e tests
```
2. Build kyverno image and load to cluster
```bash
$ make docker-build-kyverno-local
$ kind load docker-image ghcr.io/kyverno/kyverno:1.6-dev-latest
```
3. Install Kyverno using Helm
```bash
$ helm install -n kyverno kyverno kyverno/kyverno --version 2.1.4
```
4. Upgrade Kyverno to dev chart
```bash
$ helm upgrade -n kyverno kyverno ./charts/kyverno/
```
5. Check for changes

### Generating YAMLs
If you make changes to any of the CRD structs you need to run the following commands to regenerate the YAML files:
```
make kustomize-crd
make kyverno-crd 
```
Running `sudo scripts/deploy-controller-debug.sh --serverIp=<server_IP>` would apply these changed YAML files.


### Generating API classes

To generate the standard Kubernetes API code, run the [codegen](https://github.com/kyverno/kyverno/blob/main/scripts/update-codegen.sh) script.

### Troubleshooting

**1. Pulling image from private repo**

_This issue is always actual for now._

If the kyverno image is in a private repo, you should probably see **ImagePullBackOff** as a STATUS of the controller's pod. That's because the cluster lacks credentials for this repo. To add credentials to the cluster, do the next steps:
1. Delete the previous installation:

    `kubectl delete -f definitions/install.yaml`

    `kubectl delete MutatingWebhookConfiguration nirmata-kyverno-webhook-cfg`

2. Login to docker:

    `docker login`
    
    This will create `~/.docker/config.json` file with credentials
    
3. Save docker credentials to the secret:

    `DOCKER_CREDS="$(base64 ~/.docker/config.json) -w 0"`
    
    `sed "s,DOCKER_CONFIG_JSON_IN_BASE64,$DOCKER_CREDS,g" definitions/docker-registry-key.yaml > definitions/docker-creds.yaml`
    
    `kubectl create -f definitions/docker-creds.yaml`
    
4. Install controller again

    `kubectl create -f definitions/install.yaml`

**2. Taints problem when running on master node**

If your worker node is equal to the master node, and controller doesn't start, you will probably see such kind of error in its logs:

`... 1 node(s) had taints that the pod didn't tolerate ...`

To fix it execute the command:

`kubectl taint nodes --all node-role.kubernetes.io/master-`

And reinstall the controller:

`kubectl delete -f definitions/install.yaml`
    
`kubectl create -f definitions/install.yaml`
