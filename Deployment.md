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
I believe Amazon can automatically create and configure a certificate on our behalf. I'm pretty sure this is all free and also hassle free - we don't have to muck around with any configurations like we do with Let's Encrypt.

# Domain name
I bought the s2vx.com domain a while ago through GoDaddy. I have the option to connect GoDaddy to Amplify's deployed endpoint using CNAME records, but I think the configurations would be much more streamlined if I transferred the GoDaddy registration to Route 53 (Amazon's DNS service). So that's what I'm doing right now. After that, it's just a simple 1-step click I think to connect Amplify to Route 53.

# CloudFormation
WIP

# Pipeline
WIP