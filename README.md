# Noble Filter Lists

Noble Filter Lists is a small shared service that converts well-maintained
community filter lists into Apple WebKit content-blocker rules for use across
multiple apps and sites.

The production endpoints are:

- `https://filters.matthewnoble.au/health`
- `https://filters.matthewnoble.au/v1/manifest.json`
- `https://filters.matthewnoble.au/v1/apple/easylist.json`
- `https://filters.matthewnoble.au/v1/apple/easyprivacy.json`

## Trust model

The manifest is an Ed25519-signed envelope. Its Base64 payload contains the
publication date, upstream versions, converter version, rule counts, byte
counts, URLs and SHA-256 digests. Consumer apps pin
`keys/manifest-signing-public.pem`, verify the signature, and verify each
downloaded list against its digest before compiling it.

The private signing key and Cloudflare credentials are GitHub Actions secrets.
They are never committed.

## Updating

The daily GitHub Actions workflow downloads EasyList and EasyPrivacy, builds
AdGuard's pinned Safari converter, creates the two WebKit JSON rule lists,
signs their manifest, validates the Worker, and deploys the Worker plus assets.
It can also be run manually. After a successful manual deployment, and after
the first successful scheduled deployment each month, the workflow verifies
the deployed signed manifest and commits a compact publication checkpoint to
`state/latest-publication.json`. This provides an auditable record without
committing the generated rule files.

For a local update:

```sh
npm ci
export CONVERTER_TOOL_PATH=/path/to/ConverterTool
export FILTER_LIST_SIGNING_PRIVATE_KEY_PATH=/secure/path/to/signing-private.pem
scripts/update-lists.sh
node scripts/verify-manifest.mjs
npm test
npm run check
```

## Reviewing dependency updates

Dependabot checks npm and GitHub Actions weekly. Routine minor and patch
updates to development tools are grouped. Review major versions, security
fixes and changes to pinned actions separately. Check the converter version
in the release workflow manually each month, as it uses a direct download.

Inspect changes to scripts, registry URLs, lockfile integrity and action
commit IDs before running a proposed update. In a disposable checkout with
Node.js 22 and no release credentials, run the following commands.

```sh
npm ci --ignore-scripts
npm test
npm run check
```

The check bundles the Worker in dry-run mode and type-checks the project.
These checks do not exercise production conversion, signing or publication.
Keep the private key out of review builds. Opening a pull request does not
start the publisher. Merging into main affects the next scheduled or manual
run. After that run, verify the public manifest signature and both lists
against the signed digests, byte counts and rule counts.

## Sources and licences

The generated data is derived from [EasyList](https://easylist.to/) and
[EasyPrivacy](https://easylist.to/). Their copyright and licence notices remain
applicable to those lists. The conversion pipeline and Worker in this
repository are licensed under the MIT Licence.
