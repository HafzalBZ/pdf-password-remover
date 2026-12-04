# PDF Password Remover

Decrypt password-protected PDFs locally in the browser using QPDF compiled to WebAssembly. The PDF and password are processed in a disposable Web Worker and are not uploaded.

## Try the live demo first

**[Open the PDF Password Remover demo →](https://hafzalbz.github.io/pdf-password-remover/)**

Try the complete workflow in your browser before integrating the npm package.
The selected PDF and password stay on your device: the demo has no upload or
server-side decryption step.

Created and maintained by [HafzalBZ](https://github.com/HafzalBZ). The
[source code](https://github.com/HafzalBZ/pdf-password-remover), generated
WebAssembly artifacts, and reproducible build instructions are public.

## Install

```sh
npm install pdf-password-remover
```

```js
import { decryptPdf, PdfDecryptError } from 'pdf-password-remover';

try {
  const bytes = await decryptPdf(file, password);
  const decrypted = new Blob([bytes], { type: 'application/pdf' });
} catch (error) {
  if (error instanceof PdfDecryptError && error.code === 'WRONG_PASSWORD') {
    // Ask for the password again.
  }
}
```

Accepted inputs are `File`, `Blob`, `ArrayBuffer`, and typed-array views. The result is a `Uint8Array` containing an unencrypted PDF.

This package does not crack or recover unknown passwords. Only use it for documents you own or are authorized to decrypt.

## Vite

Add the package plugin once. It serves `pdf-worker.js`, `pdf-decrypt.js`, and
`pdf-decrypt.wasm` during development and emits the same version-matched files
into the production build automatically.

```js
import { defineConfig } from 'vite';
import { pdfPasswordRemoverPlugin } from 'pdf-password-remover/vite';

export default defineConfig({
  plugins: [pdfPasswordRemoverPlugin()],
});
```

Use the matching same-origin worker URL when decrypting:

```js
await decryptPdf(file, password, {
  workerUrl: `${import.meta.env.BASE_URL}vendor/pdf-password-remover/pdf-worker.js`,
});
```

## Other build systems

Copy the three runtime assets from the installed package as part of the host
application's build:

```sh
npx pdf-password-remover copy-assets public/vendor/pdf-password-remover
```

The command is explicit: installing the package does not run a `postinstall`
script or write into the consuming project.

Then pass the deployed worker URL to `decryptPdf`:

```js
const bytes = await decryptPdf(file, password, {
  workerUrl: '/vendor/pdf-password-remover/pdf-worker.js',
});
```

## Build from source

Requirements: Docker and network access for the first build.

```sh
npm run build
```

The Docker build compiles QPDF, zlib and libjpeg-turbo, then creates the JavaScript, worker, type declaration, and WASM files under `dist/`.

The repository intentionally includes both buildable source and generated `dist/` artifacts so users can inspect the implementation, rebuild it independently, or consume a reviewed release without installing a compiler toolchain.

## Contributing

Issues and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before changing the native build, public API, or generated artifacts.

Official source archives and the Emscripten image are pinned by SHA-256. The
build stops before compilation if any source hash does not match.

## Run the demo locally

```sh
./serve.sh
```

Open <http://localhost:8080>, choose a password-protected PDF, enter its
password, and download the decrypted result.

The hosted version is available at
[hafzalbz.github.io/pdf-password-remover](https://hafzalbz.github.io/pdf-password-remover/).

## Browser and server requirements

- WebAssembly and module-worker support
- HTTP or HTTPS; module workers do not run reliably from `file://`
- `application/wasm` content type for the WASM asset
- CSP permissions for the same-origin worker and WASM compilation

No `SharedArrayBuffer`, WebAssembly threads, COOP, or COEP is required.

## API and integration documentation

- [API reference](docs/API.md)
- [Integration guide](docs/INTEGRATION.md)
- [Security model](docs/SECURITY.md)
- [Changelog](CHANGELOG.md)
- [LLM quick context](llms.txt)
- [LLM complete context](llms-full.txt)

## Scope

- One operation: decrypt an in-memory PDF with a supplied password.
- QPDF runs inside a disposable browser Web Worker.
- No virtual filesystem and no QPDF command-line interface.
- The worker is terminated after every attempt.
- This does not crack or recover unknown passwords.

## Licenses

QPDF is Apache-2.0. zlib and libjpeg-turbo have permissive licenses. Preserve
their license and notice files when distributing the generated WebAssembly.

## PDF Password Remover in other languages

| Language | Source | Package |
| --- | --- | --- |
| JavaScript (browser) | [GitHub](https://github.com/HafzalBZ/pdf-password-remover) | [npm](https://www.npmjs.com/package/pdf-password-remover) |
| Node.js | [GitHub](https://github.com/HafzalBZ/pdf-password-remover-node) | [npm](https://www.npmjs.com/package/pdf-password-remover-node) |
| Python | [GitHub](https://github.com/HafzalBZ/pdf-password-remover-python) | [PyPI](https://pypi.org/project/hafzalbz-pdf-password-remover/) |
| Rust | [GitHub](https://github.com/HafzalBZ/pdf-password-remover-rust) | [crates.io](https://crates.io/crates/pdf-password-remover) |
| Go | [GitHub](https://github.com/HafzalBZ/pdf-password-remover-go) | [pkg.go.dev](https://pkg.go.dev/github.com/HafzalBZ/pdf-password-remover-go@v0.1.0) |
| C# | [GitHub](https://github.com/HafzalBZ/pdf-password-remover-csharp) | [NuGet](https://www.nuget.org/packages/HafzalBZ.PdfPasswordRemover/0.1.0) |
| Java | [GitHub](https://github.com/HafzalBZ/pdf-password-remover-java) | Pending |
| Swift | [GitHub](https://github.com/HafzalBZ/pdf-password-remover-swift) | [Swift Package Manager (v0.1.0)](https://github.com/HafzalBZ/pdf-password-remover-swift/tree/v0.1.0) |
| Kotlin | [GitHub](https://github.com/HafzalBZ/pdf-password-remover-kotlin) | Pending |
| PHP | [GitHub](https://github.com/HafzalBZ/pdf-password-remover-php) | [Packagist](https://packagist.org/packages/hafzalbz/pdf-password-remover) |
| Ruby | [GitHub](https://github.com/HafzalBZ/pdf-password-remover-ruby) | [RubyGems](https://rubygems.org/gems/pdf-password-remover) |
| Dart | [GitHub](https://github.com/HafzalBZ/pdf-password-remover-dart) | [pub.dev](https://pub.dev/packages/pdf_password_remover) |
