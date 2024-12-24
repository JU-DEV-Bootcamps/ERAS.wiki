# Tool researchs and proposals
## Design
### Figma
[Figma](https://www.figma.com/) is a web-based design tool *helping design and development teams build great products, together*. It helps design teams to work in one single, shared design file, allowing for good communication and synchronization between team members.

#### PROS
* It's a free web app.
* It's a tool known by all team members, since we're currently doing a bootcamp, learning how to use this tool.
* It provides a vast amount of tools, giving design teams great flexibility to design UIs.
* It provides functionality helping teams to work on a single file, together.

#### CONS
* Limited amount of files to work on on free version.

### Conclusion
(Mauro) It's kind of the only proposal we have.

## Testing
### Postman
(PostMan)[https://www.postman.com/] is a platform for collaborative API development.
It allows for prototype, documentation and testing for all team APIs in one place.

### cURL
(cURL)[https://curl.se/] is a command line tool used to transfer data.

#### PROS
* Lightweight tool.
* Supports an enormous amount of protocols, such as FTP, HTTP, HTTPS, SOCKS4, TCP and more.

#### CONS
* Doesn't allow team collaboration.

### Karma

### xUnit

### Conclusion

## Object Relational Mapping (ORM)
### Entity Framework Core
(Entity Framework Core)[https://learn.microsoft.com/es-es/ef/core/] is an Object Relational Mapping tool, allowing .NET developers to work on a database using .NET objects.

### Conclusion

## Frontend
### Angular Material
(Angular Material)[https://material.angular.io/] is a component library, based on Material Design, designed specially for Angular.

#### PROS
* Built by the Angular Team
* Provides features like DatePicker

### NG Bootstrap
(NG Bootstrap)[https://ng-bootstrap.github.io/#/home] is a library which provides common widgets, like carousels, modals and tooltips, making the page's styling process simple.
It's built on Angular and bootstrap.
> As simple as Angular & Bootstrap CSS. Nothing else. If you know Angular, you also know ng-bootstrap.

#### PROS
* Free
* Devs on team already have experience with Bootstrap
* Built on Angular
* Accesible elements. They already have their aria attributes

### Conclusion

## Charts
### Chart js
(ChartJS)[https://www.chartjs.org/] is a very popular and easy-to-use JavaScript chart library.
* Offers basic charts like bars, lines, pies, etc.
* Not specifically designed for Angular
* Requires a wrapper like ng2-charts to integrate with Angular.

#### PROS
* Easy to learn and use
* Widely used outside of Angular
* Good for quick basic charts
* Large community and documentation

### NGX Charts
(NGX Charts)[https://swimlane.gitbook.io/ngx-charts] is an Angular-specific chart framework.
* Offers a wide variety of chart types including heat maps
* Designed to work natively with Angular
* Provides a more robust and customizable API than Chart.js

#### PROS
* Native integration with Angular
* More flexibility and customization options
* Support for multiple chart types
* Better performance in Angular applications
* Active community of Angular developers

### D3
(D3)[https://d3js.org/] is a Javascript library used to visualize data on the browser. It allows interactive, dynamic data visualization.

#### PROS
* Free
* Open-Source
* Offers a vast amount of chart types, including heat maps and normal maps
* Offers tools to quickly visualize data, such as a CSV Parser
* Offers a quick way to represent a map of the USA
* Light-weight (npm package is 871 kB)

#### CONS
* Is unknown how easy would be to provide maps for aountries other than the USA

### Apexcharts
(Apexcharts)[https://apexcharts.com/] is a Javascript library for making modern and Interactive Charts

#### PROS
* Free
* Open-source
* Offers a vast amount of chart types, including heat maps and normal maps

#### CONS
* Doesn't allow a way to implement maps
* npm's package is heavy (4.9 MB)

### Conclusion
(David) In conclusion, I think we should use NGX Charts, primarily because it has native integration within Angular. However, I don't have experience using Angular or NGX Charts, so we should consult with the front-end trainer to know what other details we should take into account. However Chart JS is a good tool too, we should keep it as a second option.

## Frontend
### Angular 19
(Angular)[https://angular.dev/] is a front-end, component based framework, built on Typescript.

#### PROS
* Currently doing a bootcamp were all team members are learning it.
* Support from trainer when in trouble
* Usage of Typescript, meaning help from type checking
* Usage of components, allowing development of reusable code.

#### CONS
* Lack of experience

### Conclusion

## Backend
### ASP.NET 8
(ASP.NET)[https://dotnet.microsoft.com/es-es/apps/aspnet]

#### PROS
* Thought to develop monolithic web applications
* (Long Term Support)[https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core] until November 2026

### ASP.NET Core 3.1
(ASP.NET Core)[https://dotnet.microsoft.com/es-es/learn/aspnet/what-is-aspnet-core] is a modern web development framework, running on Linux, Windows, macOS and Docker.

#### PROS
* Multi-platform
* Open Source
* Runs on Docker
* Considered as "pretty stable" by Trainer
* It contains technologies like Razor Pages, allowing for developers to insert C# code alongside Javascript
* Different ASP.NET Core version can coexist on the same server

#### CONS
* (Long Term Support)[https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core] has ended on 2022

### Conclusion

## Data analysis
### .....
> .....

#### Conclusion

## Documentation
### Swagger
(Swagger)[https://swagger.io/] 

### Conclusion

## Container
### Docker
(Docker)[https://www.docker.com/] is a software platform that allows you to build, test, and deploy applications quickly.
Docker packages software into standardized units called containers that have everything the software needs to run including libraries, system tools, code, and runtime.

#### PROS
* Provides the same environment to all team members, avoiding "but it worked on my machine" problems.
* All team members are currently on a bootcamp, learning how to use it
* Support from trainer, if needed

#### CONS
* Lack of experience

#### Docker images
1. 
2. 
3. 

### Conclusion
(Mauro) Docker is the only proposal, has good integration with ASP.NET frameworks and everyone on the team has the same knowledge and experience with it.

## CI/CD
### GitLab
(GitLab)[https://about.gitlab.com/]

#### PROS
* Free tier with limitations (5 users per top-level group and 400 compute minutes per month)

### Github Actions
(GitHub Actions)[https://github.com/features/actions]

#### PROS
* Free tier with limitations (500MB and 2000CI/CD minutes)
* Larger community

### Conclusion