This page describes how I've set up our deployment architecture.

# AWS Amplify

Initially I looked into Kubernetes since I wanted to get more experience with it. However, since our website is just a static page, I decided running some kind of container orchestration is pretty overkill. I may revisit some other container orchestration solutions down the line, probably something like Amazon ECS to migrate THRUSTIN and Functional Vote backends.

I looked through some static host options and chose [AWS Amplify](https://aws.amazon.com/amplify/) for a simple hosting and continuous deployment process. Essentially, we give Amplify some basic configurations telling it where to find our repo and how to build the project. Amplify takes it from there and builds, publishes, hosts all the static files we need. Yeah, and I'm sticking with AWS so I can get more experience with it for work.

# Build configurations

To tell Amplify how to build our project, we write some configurations in an amplify.yml file that sits at the root of the S2VX project. I followed a guide to get most of this down:

```yaml  
# https://swimburger.net/blog/dotnet/how-to-deploy-blazor-webassembly-to-aws-amplify
version: 1
applications:
  - frontend:
      phases:
        preBuild:
          commands:
            - curl -sSL https://dot.net/v1/dotnet-install.sh > dotnet-install.sh
            - chmod +x *.sh
            - ./dotnet-install.sh -c 5.0 -InstallDir ./dotnet5
            - ./dotnet5/dotnet --version
        build:
          commands:
            - ./dotnet5/dotnet publish -c Release -o release
      artifacts:
        baseDirectory: /release/wwwroot
        files:
          - '**/*'
      cache:
        paths: []
    appRoot: S2VX.Web
```

What this essentially does is go into the S2VX.Web subfolder, install .NET to the container, publish the Blazor project static files, and indicate to Amplify where those published files are. Amplify will then host those published files so that they're publicly accessible.

# SSL
Amazon automatically creates and configures an SSL/TLS certificate on our behalf. I'm pretty sure this is all free and also hassle free - we don't have to muck around with any configurations like we do with Let's Encrypt.

# Domain name
I bought the s2vx.com domain a while ago through GoDaddy. I do have the option to connect GoDaddy to Amplify's endpoint using CNAME records, but I think the configurations would be easier and more streamlined if I just transferred the GoDaddy registration to Route 53 (Amazon's DNS service) instead. So that's what I did, and it's just a simple 1-step click to connect s2vx.com to Amplify now.

# CDK
WIP

why can't you register a domain through CDK? because registering a domain requires a 12 month commitment from the registrar. it's not a resource that can be readily brought up and down like other AWS cloud service https://stackoverflow.com/a/60594553/13183186

i don't recommend configuring hosted zones in CDK.  see https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/troubleshooting-domain-unavailable.html

dotnet build

cdk diff

cdk synth

cdk deploy
- after a deployment, the site is not automatically built. you have to either manually initiate a build or push a new commit to trigger the amplify build and host process.

cdk destroy
- Make sure to clear out webhooks on GitHub repo



# Pipeline
WIP