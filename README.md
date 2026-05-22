# Wait For Older Runs Action

Waits until older in-progress runs of the current workflow on the current branch have finished.

This is useful for workflows that push commits, where concurrent runs could conflict with each other. Unlike GitHub Actions `concurrency`, this action does not cancel pending runs. Each run waits for earlier active runs and then continues.

## Usage

```yaml
permissions:
  # To wait for older runs
  actions: read
  # To push the commit
  contents: write

jobs:
  example:
    runs-on: ubuntu-latest
    steps:
    - name: Wait for older runs
      uses: Wurst-Imperium/wait-for-older-runs@v1
    - name: Checkout repository
      uses: actions/checkout@v6
      with:
        # Important: Checkout the latest commit after waiting,
        # otherwise you'll still get conflicts!
        ref: ${{ github.ref_name }}
    - name: Change some files
      run: echo "Hello from run number ${{ github.run_number }}!" >> example.log
    - name: Commit and push
      run: |
        git add example.log
        git commit -m "Update example.log"
        git push
```
