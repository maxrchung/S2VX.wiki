This page describes how I've set up our deployment architecture.

# AWS Amplify

Initially I looked into Kubernetes since I wanted to get more experience with it. However, since our website is just a static page, I decided running some kind of container orchestration is pretty overkill. I may revisit some other container orchestration solutions down the line, probably something like Amazon ECS to migrate THRUSTIN and Functional Vote backends.

I looked through some static host options and chose [AWS Amplify](https://aws.amazon.com/amplify/) for a simple hosting and continuous deployment process. Essentially, we give Amplify some basic configurations telling it where to find our repo and how to build the project. Amplify takes it from there and builds, publishes, hosts all the static files we need. Yeah, and I'm sticking with AWS so I can get more experience with it for work.

# Amplify build spec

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

To use CDK, first I created a C# project using the CDK .NET template. Then in the project we specify a "Stack", which is a bundle of resources that we want to deploy into AWS. In our case, we really only have 1 resource, our Amplify app, that we want to deploy in our stack. So the bulk of all the CDK code is pretty much just this:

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
        var branch = app.AddBranch("release");
        var domain = app.AddDomain("s2vx.com");
        domain.MapRoot(branch);
    }
}
```

I think it's pretty self explanatory, but basically it's just a few configurations to create and set up our Amplify app. Next, we need to go to the root of our repository and create a cdk.json file. This file tells our CDK tools how to execute our deployment. Here's probably the most important line in there that tells CDK how to build and run our S2VX.Deploy project:

```json
"app": "dotnet run -p S2VX.Deploy/S2VX.Deploy.csproj",
```

After we install the CDK CLI, we can now run some CDK commands to execute our deploy. We can run these locally on our machines, but in the next section of this wiki, I'll show how we can hook this up with GitHub actions to run this automatically for new releases.

* `cdk synth` Compiles our CDK code into a template file. This checks for any errors and makes sure everything is good for deployment.
* `cdk diff` Run this to see the changes with our synthesized template and what's currently deployed.
* `cdk deploy` Deploys our template to AWS. Note that for Amplify, CDK doesn't automatically start the building and hosting the site. This is because CDK is a tool that's only responsible for the infrastructure. We have to either push a new commit to trigger the Amplify build or manually go into the console to initiate a build:

![image](https://user-images.githubusercontent.com/3955187/134795472-f82b12ab-c487-4ee2-815f-e7fb28f34051.png)

* `cdk destroy` Destroys the resources associated with our template. For Amplify, we have to be a bit careful and manually clean up webhooks in our GitHub repository. Amplify doesn't have a process (yet? ever?) to go into the repo and do this for us.

![image](https://user-images.githubusercontent.com/3955187/134795384-23cf46de-3925-4fca-bde3-00550fe0b8e6.png)

One question that I had was - Can we manage our domain name through CDK as well? And the answer I found was, not really. I wouldn't recommend it. Some domain related things can't be done through CDK, for instance, you can't register a domain. This is because domain registration requires a 12 month commitment from the registrar. So, registration is not a resource that can be frequently brought up and down like other AWS services. You're pretty much stuck with clicking through the console to handle anything registration related. Here's [a post](https://stackoverflow.com/a/60594553/13183186) with more details.

There are some domain configurations you can control through CDK, for example hosted zones. Hosted zones are like DNS record sets. They contain DNS records that allow you to to configure a domain's DNS rules. However, I've found that provisioning and destroying these zones frequently with CDK is not a good idea. Every time you create a zone, it seems like there are new name servers that are added. You have to apparently manually go into your domain registration options to correct for the name servers, in addition to waiting around for up to 48 hours for changes to propagate. For more details, see [this documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/troubleshooting-domain-unavailable.html).

# Pipeline

In this step, we're going to hook up the CDK tool to our GitHub actions so that whenever we get a new change on our release branch, we'll deploy new website changes. This should be relatively straightforward, though I don't really have the full capability to test this because the release branch isn't ready yet.

Here's the main snippet we're going to add to our GitHub action YAML to enable the CDK behavior, using [this GitHub action](https://github.com/two4suited/aws-cdk-dotnet-github-action):

```yaml
- name: CDK deploy
  uses: two4suited/aws-cdk-dotnet-github-action@master
  with:
    cdk_subcommand: 'deploy'
    args: '--require-approval never'
  env:
    AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
    AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    AWS_DEFAULT_REGION: ${{ secrets.AWS_DEFAULT_REGION }}
```

