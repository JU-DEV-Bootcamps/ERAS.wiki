# Libraries  to create PDF


## Frontend - [html2canvas](https://www.npmjs.com/package/html2canvas-pro) - [jsPDF](https://www.npmjs.com/package/jspdf)

```typescript
import { jsPDF } from "jspdf";
import html2canvas from "html2canvas-pro";

@Component({
  selector: "app-pdf",
  templateUrl: "./pdf.component.html",
  styleUrls: ["./pdf.component.css"],
})
export class PdfComponent {
  constructor() {}

  generatePDF() {
    const element = this.contentToExport.nativeElement;

    html2canvas(element, { scale: 2, useCORS: true })
      .then((canvas) => {
        const imgData = canvas.toDataURL("image/png");
        const pdf = new jsPDF("p", "mm", "a4");
        const imgWidth = 208;
        const imgHeight = (canvas.height * imgWidth) / canvas.width;
        pdf.addImage(imgData, "PNG", 0, 0, imgWidth, imgHeight);
        pdf.save("output.pdf");
      })
      .catch((error) => {
        console.error("Error al generar el PDF:", error);
      });
  }
}

```

