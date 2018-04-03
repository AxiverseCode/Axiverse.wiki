Thank you for considering contributing to the project. An easy way to start contributing is to pick an easy issue to work on from the issues tab. If you're interested in developing a new feature, you can grab one which is defined in the technical documentation which hasn't been implemented. Alternatively, you can propose a new feature in the issues tab and we can have a conversation about it to make sure that we would end up somewhere where the change can be incorporated into the code base.

Join our [Discord Channel](https://discord.gg/dEwzpPe) if you're interested and we can talk about contributing!

## Setup
In order to run the server and client code, you will need Visual Studio 2017, which the community edition can be [downloaded for free](https://www.visualstudio.com/downloads/). Currently only Windows is supported for client development as we utilize DirectX for the graphics library. For server development, Linux is both supported and encouraged as the operating system for servers.

To run the web interfaces, Node.js is required and the following global packages installed in additions to the packages defined in [Web/package.json](https://github.com/AxiverseCode/Axiverse/blob/master/Web/package.json)

    npm -i -g typescript
    npm -i -g ts-node