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

# AWS Cloud Development Kit

The [AWS Cloud Development Kit (CDK)](https://aws.amazon.com/cdk/) is a programmatic way to manage [infrastructure of code](https://en.wikipedia.org/wiki/Infrastructure_as_code). It allows us to use a programming language, like C#, to determine the resources and configurations we want in AWS. It's probably overkill to use CDK for a small Amplify project like this, but I think it's been an interesting tool to pick up and relieves us of having to manually click things in the console.

To use CDK, first I created a C# project using the CDK .NET template. I called it S2VX.Deploy. Then we specify a "Stack", which is a bundle of resources that we want to deploy into AWS. In our case, we really only 1 resource, our Amplify app, that we want to deploy in our stack. So the bulk of all the CDK code is pretty much just this:

```csharp
public class S2VXStack : Stack {
    internal S2VXStack(Construct scope, string id, IStackProps props = null) : base(scope, id, props) {
        var app = new Amplify.App(this, "S2VX.Amplify", new Amplify.AppProps {
            // Configurations for Amplify to find and access our repo
            SourceCodeProvider = new GitHubSourceCodeProvider(new GitHubSourceCodeProviderProps {
                Owner = "maxrchung",
                Repository = "S2VX",
                OauthToken = SecretValue.PlainText(
                    // Personal access token generated for my GitHub account
                    System.Environment.GetEnvironmentVariable("PERSONAL_ACCESS_TOKEN")
                )
            }),
        });

        // Links our s2vx.com domain to the repository branch
        var branch = app.AddBranch("amplify-deploy");
        var domain = app.AddDomain("s2vx.com");
        domain.MapRoot(branch);
    }
}
```

I think it's pretty self explanatory, but basically it's just a few configurations to set up our Amplify app. Next, we need to go to the root of our repository and create a cdk.json file there. This file tells our CDK tools how to execute our CDK deploy. Here's probably the most important line in there that tells CDK how to build and run our S2VX.Deploy project:

```json
"app": "dotnet run -p S2VX.Deploy/S2VX.Deploy.csproj",
```

After we install the CDK CLI, we can now run some CDK commands to execute our deploy.

```bash
# Compiles our CDK code into a CDK template
# This checks for any errors and makes sure everything is good for deployment
cdk synth

# We can run this to see the changes with our synthesized template and what's currently deployed
cdk diff

# Deploy the template
# Note that for Amplify, we still have to manually initiate a build or push a new commit to trigger the amplify build and host process
cdk deploy

# Destroys the resources associated with our template
# For Amplify, we need to manually cleanup webhooks in our GitHub repository
cdk destroy
```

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