Welcome to the fluent-ai wiki!


## Development 



fluentAI runs on a small netCup VPS. 
When changes are pushed to development or main, a [git workflow action](https://github.com/fluent-ai/fluent-ai/tree/development/.github/workflows) builds the project with ```nx build fluent``` and copies the build over to the server via ssh

Changes to the dev branch trigger [check.yml](https://github.com/fluent-ai/fluent-ai/blob/development/.github/workflows/check.yml), which builds and copies to a staging folder and calculates [a hash for the actual files](https://github.com/fluent-ai/fluent-ai/blob/development/getHash.js) (different to the git hash, as this changes with any commit even if no files have changes) 

Changes to the main branch trigger [deploy.yml](https://github.com/fluent-ai/fluent-ai/blob/development/.github/workflows/deploy.yml), which calculates a hash,  skipping the build process if there are no changes. 
Staging or a fresh build are then copied to the build folder on the server and the build script (build.sh) is run via ssh on the server. 


