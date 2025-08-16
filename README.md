# PDF Viewer Standalone Component

This is a simplified, standalone version of the PDF viewer component that can be used independently without the complex dependencies of the original application.

## Features

- PDF viewing with zoom controls
- Annotation support (text and signatures)
- Drag and drop functionality
- Print and download options
- Responsive design
- Arabic language support

## Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm start
```

3. Open your browser and navigate to `http://localhost:4200`

## Usage

### Basic Usage

```typescript
import { PdfViewerComponent } from './shared-utils/components/pdf-viewer/pdf-viewer.component';

@Component({
  selector: 'app-demo',
  template: `
    <app-pdf-viewer
      [pdfUrl]="'path/to/your/document.pdf'"
      [isViewOnly]="false"
      [attachmentActions]="attachmentActions"
    ></app-pdf-viewer>
  `,
  imports: [PdfViewerComponent]
})
export class DemoComponent {
  attachmentActions = {
    canAddNote: true,
    canAddSignature: true,
    canPrint: true,
    canDownload: true
  };
}
```

### Input Properties

- `pdfUrl`: URL or path to the PDF file
- `isViewOnly`: Boolean to enable/disable editing features
- `attachmentActions`: Object defining available actions
- `sendingOwnerID`: ID for the document owner
- `attachmentID`: ID for the attachment
- `pdfType`: Type of PDF ('draft' or 'correspondence')
- `fileAdditions`: Array of existing annotations

### Attachment Actions

```typescript
interface AttachmentAction {
  canAddNote?: boolean;
  canAddSignature?: boolean;
  canPrint?: boolean;
  canDownload?: boolean;
  canDownloadWithoutWaterMark?: boolean;
  canPrintWithoutWaterMark?: boolean;
  canIncludeBarcode?: boolean;
}
```

## Dependencies

The component uses the following main dependencies:

- `ng2-pdf-viewer`: For PDF rendering
- `@angular/cdk`: For drag and drop functionality
- `primeng`: For UI components (drawer, dialog)
- `@angular/forms`: For form handling

## Customization

### Styling

The component uses Tailwind CSS classes for styling. You can customize the appearance by modifying the SCSS file or overriding the CSS classes.

### Adding New Features

The component is designed to be extensible. You can add new annotation types, modify the toolbar, or add new functionality by extending the component.

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge

## License

This component is part of a larger application and follows the same licensing terms. 