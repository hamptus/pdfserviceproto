# pdfserviceproto

Protocol Buffers contract and generated Go gRPC stubs for a PDF generation service. The repository contains the service schema and compiled Go bindings only; no server implementation, client application, or build scripts are included.

## Schema

`proto/pdfservice.proto` uses Protobuf edition 2023 and defines the `pdfservice` package:

- Service `PDFService` with one unary RPC, `GeneratePDF(PDFRequest) returns (PDFResponse)`.
- `PDFRequest` with a single `string html_content` field.
- `PDFResponse` with a single `bytes pdf_content` field.
- Go package option `proto/pb`.

```proto
service PDFService {
  rpc GeneratePDF (PDFRequest) returns (PDFResponse);
}
```

## Project layout

| Path | Purpose |
| --- | --- |
| `proto/pdfservice.proto` | Service and message definitions |
| `proto/pb/pdfservice.pb.go` | Generated message types (protoc-gen-go v1.36.6, protoc v5.29.3) |
| `proto/pb/pdfservice_grpc.pb.go` | Generated gRPC client and server interfaces (protoc-gen-go-grpc v1.5.1) |
| `go.mod` | Go module declaration (`github.com/hamptus/pdfserviceproto`, Go 1.24) |

## Generated Go API

Package `pb` exports:

- `PDFServiceClient` with `GeneratePDF(ctx, *PDFRequest, ...grpc.CallOption) (*PDFResponse, error)` and `NewPDFServiceClient`.
- `PDFServiceServer` plus `RegisterPDFServiceServer` and `UnimplementedPDFServiceServer` for server implementations.
- `PDFRequest` (`HtmlContent`) and `PDFResponse` (`PdfContent`) message types.

The generated files import `google.golang.org/grpc` and `google.golang.org/protobuf`. `go.mod` does not list those modules as requirements, so a consumer module needs to provide them before building the `proto/pb` package.
