# Tool researchs and proposals
## Design
### Figma
[Figma](https://www.figma.com/) is a web-based design tool *helping design and development teams build great products, together*. It helps design teams to work in one single, shared design file, allowing for good communication and synchronization between team members.
| **PROS**                                                                                   | **CONS**                                      |
|-------------------------------------------------------------------------------------------|-----------------------------------------------|
| It's a free web app.                                                                       | Limited amount of files to work on in free version. |
| It's a tool known by all team members, since we're currently doing a bootcamp, learning how to use this tool. |                                               |
| It provides a vast amount of tools, giving design teams great flexibility to design UIs.   |                                               |
| It provides functionality helping teams to work on a single file, together.               |                                               |


### Conclusion
(Mauro) It's kind of the only proposal we have.

## Testing
### Postman
[PostMan](https://www.postman.com/) is a platform for collaborative API development.
It allows for prototype, documentation and testing for all team APIs in one place.

### cURL
[cURL](https://curl.se/) is a command line tool used to transfer data.

| **PROS**                                             | **CONS**                          |
|------------------------------------------------------|-----------------------------------|
| Lightweight tool.                                    | Doesn't allow team collaboration. |
| Supports an enormous amount of protocols, such as FTP, HTTP, HTTPS, SOCKS4, TCP, and more.|

### Karma

### xUnit

### Conclusion

## Object Relational Mapping (ORM)
### Entity Framework Core
[Entity Framework Core](https://learn.microsoft.com/es-es/ef/core/) is an Object Relational Mapping tool, allowing .NET developers to work on a database using .NET objects.

### Conclusion

## Frontend
### Angular Material
[Angular Material](https://material.angular.io/) is a component library, based on Material Design, designed specially for Angular.

#### PROS
* Built by the Angular Team
* Provides features like DatePicker

### NG Bootstrap
[NG Bootstrap](https://ng-bootstrap.github.io/#/home) is a library which provides common widgets, like carousels, modals and tooltips, making the page's styling process simple.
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
[ChartJS](https://www.chartjs.org/) is a very popular and easy-to-use JavaScript chart library.
* Offers basic charts like bars, lines, pies, etc.
* Not specifically designed for Angular
* Requires a wrapper like ng2-charts to integrate with Angular.

#### PROS
* Easy to learn and use
* Widely used outside of Angular
* Good for quick basic charts
* Large community and documentation

#### Example
This minimal setup demonstrates how to display a basic chart in an Angular app.

**app.component.ts**
```typescript
import { Component, OnInit } from '@angular/core';
import { Chart, registerables } from 'chart.js';
// Register Chart.js components globally
Chart.register(...registerables);

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css'],
})
export class AppComponent implements OnInit {
  chart: any;

  ngOnInit(): void {
    this.chart = new Chart('MyChart', this.config)
  }

public config: any = {
    type: 'bar',
    data: {},
    options: {}
  }
}
```

**app.component.ts**
```html
<div class="chart">
  <canvas id="MyChart">{{ chart }}</canvas>
</div>
```
### NGX Charts
[NGX Charts](https://swimlane.gitbook.io/ngx-charts) is an Angular-specific chart framework.
* Offers a wide variety of chart types including heat maps
* Designed to work natively with Angular
* Provides a more robust and customizable API than Chart.js

#### PROS
* Native integration with Angular
* More flexibility and customization options
* Support for multiple chart types
* Better performance in Angular applications
* Active community of Angular developers

#### Example
Here's a simple example of how to use ngx-charts in an Angular app.

**app.module.ts**

```typescript
import { NgxChartsModule } from '@swimlane/ngx-charts';

@NgModule({
  declarations: [
    // Your components here
  ],
  imports: [
    // Other modules
    NgxChartsModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```
**app.component.ts**
```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  barChartData = [
    { name: 'A', value: 10 },
    { name: 'B', value: 20 },
    { name: 'C', value: 15 }
  ];
}
```
**app.component.html**
```typescript
<ngx-charts-bar-vertical
  [view]="[500,300]"
  [results]="barChartData">
</ngx-charts-bar-vertical>
```

### D3
[D3](https://d3js.org/) is a Javascript library used to visualize data on the browser. It allows interactive, dynamic data visualization.

#### PROS
* Free
* Open-Source
* Offers a vast amount of chart types, including heat maps and normal maps
* Offers tools to quickly visualize data, such as a CSV Parser
* Offers a quick way to represent a map of the USA
* Light-weight (npm package is 871 kB)
#### CONS
* Is unknown how easy would be to provide maps for countries other than the USA

#### Example
Here is a simple example of how to integrate D3.js into an Angular application

**app.component.ts**
```typescript
// Example of an Angular component encapsulating a D3.js visualization
import { Component, ElementRef, OnInit, OnDestroy } from '@angular/core';
import * as d3 from 'd3';

@Component({
  selector: 'app-d3-chart',
  template: '<div class="chart"></div>',
  styleUrls: ['./d3-chart.component.css']
})
export class D3ChartComponent implements OnInit, OnDestroy {
  constructor(private elementRef: ElementRef) {}

  ngOnInit(): void {
    // Initialize D3.js chart within the component's native element
    const svg = d3.select('figure#barChart')
      .append('svg')
      .attr('width', 400)
      .attr('height', 200)
      .append('circle')
      .attr('cx', 200)
      .attr('cy', 100)
      .attr('r', 50)
      .style('fill', 'red');
  }

  ngOnDestroy(): void {
    // Clean up D3.js chart when component is destroyed
    d3.select(this.elementRef.nativeElement).select('.chart').selectAll('*').remove();
  }
}
```
**app.component.html**
```html
<figure id="barChart"></figure>
```

### Apexcharts
[Apexcharts](https://apexcharts.com/) is a Javascript library for making modern and Interactive Charts

| **PROS**                                    | **CONS**                                  |
|---------------------------------------------|-------------------------------------------|
| Free                                        | Doesn't allow a way to implement maps    |
| Open-source                                 | npm's package is heavy (4.9 MB)          |
| Offers a vast amount of chart types, including heat maps and normal maps |                                           |


#### Example
Here is a simple of example of a chart using Apexcharts

**app.component.ts**
```typescript
import { Component, ViewChild } from "@angular/core";

import {
  ChartComponent, ApexAxisChartSeries, ApexChart, ApexXAxis, ApexTitleSubtitle
} from "ng-apexcharts";

export type ChartOptions = {
  series: ApexAxisChartSeries;
  chart: ApexChart;
  xaxis: ApexXAxis;
  title: ApexTitleSubtitle;
};

@Component({
  selector: "app-root",
  templateUrl: "./app.component.html",
  styleUrls: ["./app.component.css"]
})
export class AppComponent {
  @ViewChild("chart") chart: ChartComponent;
  public chartOptions: Partial<ChartOptions>;
  constructor() {
    this.chartOptions = {
      series: [
        {
          name: "My-series",
          data: [10, 41, 35, 51, 49, 62, 69, 91, 148]
        }
      ],
      chart: {
        height: 350,
        type: "bar"
      },
      title: {
        text: "My First Angular Chart"
      },
      xaxis: {
        categories: ["Jan", "Feb",  "Mar",  "Apr",  "May",  "Jun",  "Jul",  "Aug", "Sep"]
      }
    };
  }
}
```
**app.component.html**
```html
 <div style="text-align:center">
  <apx-chart
    [series]="chartOptions.series"
    [chart]="chartOptions.chart"
    [xaxis]="chartOptions.xaxis"
    [title]="chartOptions.title"
  ></apx-chart>
</div>
```
### Conclusion
(David) In conclusion, I think we should use NGX Charts, primarily because it has native integration within Angular. However, I don't have experience using Angular or NGX Charts, so we should consult with the front-end trainer to know what other details we should take into account. However Chart JS is a good tool too, we should keep it as a second option.

## Frontend
### Angular 19
[Angular](https://angular.dev/) is a front-end, component based framework, built on Typescript.

| **PROS**                                                         | **CONS**               |
|------------------------------------------------------------------|------------------------|
| Currently doing a bootcamp where all team members are learning it | Lack of experience    |
| Support from trainer when in trouble                             |                        |
| Usage of Typescript, meaning help from type checking             |                        |
| Usage of components, allowing development of reusable code       |                        |

### Conclusion

## Backend
### ASP.NET 8
[ASP.NET](https://dotnet.microsoft.com/es-es/apps/aspnet)

#### Introduction
.NET 8 is the latest version of Microsoft's .NET platform, released in November 2023 as a Long-Term Support (LTS) version. This release marks an important step in the platform's evolution, consolidating the improvements from previous versions and offering new features and enhancements. Below, we will detail the key reasons to use .NET 8 and the impact it has on application development.

#### PROS
* Thought to develop monolithic web applications
* [Long Term Support](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core) until November 2026
* .NET 8 improves the tools available for developers, such as the CLI (Command-Line Interface), Visual Studio IDE, and Visual Studio Code.
* .NET MAUI enables the development of mobile and desktop applications for iOS, Android, Windows, and macOS with a single codebase.
* Compatibility and Easy Migration 

### ASP.NET Core 3.1
[ASP.NET Core](https://dotnet.microsoft.com/es-es/learn/aspnet/what-is-aspnet-core) is a modern web development framework, running on Linux, Windows, macOS and Docker.
.NET 5.0, developed later on, is the union between .NET Core 3.1 and .NET Framework 4.0. Future .NET versions (6.0, 7.0 and 8.0) are improvements of them.

| **PROS**                                                                                   | **CONS**                                      |
|--------------------------------------------------------------------------------------------|-----------------------------------------------|
| Multi-platform                                                                             | [Long Term Support](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core) has ended on 2022            |
| Open Source                                                                                | Uses C# 8.0 |
| Runs on Docker                                                                             | Microsoft itself suggests start migrating to .NET 6.0|
| Considered as "pretty stable" by Trainer                                                   ||
| 3.1 version has a wide public adoption                                                     ||
| It contains technologies like Razor Pages, allowing for developers to insert C# code alongside Javascript ||
| Different ASP.NET Core version can coexist on the same server                              ||

### Conclusion

## Data analysis
### .....
> .....

#### Conclusion
Using .NET 8 is a great choice for new development projects as well as migrating existing applications. Its platform unification, performance improvements, cross-platform compatibility, and developer productivity features make it ideal for developers building modern, secure, and scalable applications. As an LTS version, .NET 8 provides long-term stability, which is crucial for enterprise-level applications and critical projects. If you’re looking to build applications that run across multiple platforms and environments, .NET 8 is the platform to choose.

## Container
### Docker
[Docker](https://www.docker.com/) is a software platform that allows you to build, test, and deploy applications quickly.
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
[GitLab](https://about.gitlab.com/)

#### PROS
* Free tier with limitations (5 users per top-level group and 400 compute minutes per month)

### Github Actions
[GitHub Actions](https://github.com/features/actions)

#### PROS
* Free tier with limitations (500MB and 2000CI/CD minutes)
* Larger community

### Conclusion