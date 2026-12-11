# ruvox Homebrew tap and Scoop bucket

The ruvox installer CLI (`ruvox`): install ruvox on a Kubernetes cluster from
macOS or Windows, then `status`, `upgrade`, `versions`, `rollback`, `doctor`.

macOS (or Linux with Homebrew):

    brew install ruvox-ai/tap/ruvox

Windows:

    scoop bucket add ruvox https://github.com/ruvox-ai/homebrew-tap
    scoop install ruvox/ruvox

Both install the npm package and Node.js. With Node.js 18.17+ already there:
`npm install -g ruvox`.

The files here are generated on each ruvox release; changes made here are
overwritten.
