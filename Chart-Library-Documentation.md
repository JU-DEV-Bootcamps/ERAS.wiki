
## ApexCharts with ng-apexcharts

Modern JavaScript library for creating dynamic charts, and its Angular wrapper, ng-apexcharts, makes it easy to integrate into Angular applications.

### Key Features
- Supports a variety of chart types: heatmaps, bar charts, pie charts, line charts, and more.
- Highly customizable and interactive visualizations.
- Responsive design that adapts to different screen sizes.
- Built-in theming options that can complement Angular Material’s styling.

### Open Source & Community
- **License**: Open source under MIT, free for most use cases.
- **Community**: Actively maintained with regular updates and support.


### Installation

```bash
npm install apexcharts ng-apexcharts
```

### Package.json Dependencies
Add these dependencies:
```json
{
  "dependencies": {
    "apexcharts": "^3.47.0",
    "ng-apexcharts": "^19.0.0"
  }
}
```

### Usage in Standalone Components

```typescript
import { NgApexchartsModule } from 'ng-apexcharts';

@Component({
  standalone: true,
  imports: [NgApexchartsModule]
})
```

### Example Heat Map Implementation

```typescript
import { Component } from '@angular/core';
import { NgApexchartsModule } from 'ng-apexcharts';

@Component({
  standalone: true,
  imports: [NgApexchartsModule],
  template: `
    <apx-chart
      [series]="series"
      [chart]="chartOptions"
      [dataLabels]="dataLabels"
      [title]="title">
    </apx-chart>
  `
})
export class HeatmapComponent {
  chartOptions = {
    type: 'heatmap',
    height: 350
  };
  
  dataLabels = {
    enabled: true
  };
}
```

### Documentation Resources
- Official Documentation: https://apexcharts.com/docs/angular-charts/
- Heat Map Examples: https://apexcharts.com/angular-chart-demos/heatmap-charts/
- API Reference: https://apexcharts.com/docs/options/



