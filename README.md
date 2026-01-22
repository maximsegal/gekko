# Gekko [![npm](https://img.shields.io/npm/dm/gekko.svg)]() [![Build Status](https://travis-ci.org/askmike/gekko.png)](https://travis-ci.org/askmike/gekko) [![Build status](https://ci.appveyor.com/api/projects/status/github/askmike/gekko?branch=stable&svg=true)](https://ci.appveyor.com/project/askmike/gekko)

![Gordon Gekko](http://mikevanrossum.nl/static/gekko.jpg)

*The most valuable commodity I know of is information.*

-Gordon Gekko

Gekko is a Bitcoin TA trading and backtesting platform that connects to popular Bitcoin exchanges. It is written in JavaScript and runs on [Node.js](http://nodejs.org).

*Use Gekko at your own risk.*

## Documentation

See [the documentation website](https://gekko.wizb.it/docs/introduction/about_gekko.html).

## Installation & Usage

See [the installing Gekko doc](https://gekko.wizb.it/docs/installation/installing_gekko.html) for detailed instructions including platform-specific guides.

### Prerequisites

- **Node.js** (version 8.11.2 or higher) - Download from [nodejs.org](https://nodejs.org/en/)
- **Git** - See [installation guide](https://www.linode.com/docs/development/version-control/how-to-install-git-on-linux-mac-and-windows/)

### Quick Installation

1. **Clone the repository:**

   ```bash
   git clone git://github.com/askmike/gekko.git -b stable
   cd gekko
   ```

2. **Install Gekko dependencies:**

   ```bash
   npm install --only=production
   ```

   > **Note:** You may see vulnerability warnings from NPM. Do not run `npm audit --force` as it will break Gekko.

3. **Install Gekko Broker dependencies:**

   ```bash
   cd exchange
   npm install --only=production
   cd ..
   ```

4. **Start Gekko:**

   ```bash
   node gekko --ui
   ```

   Or using npm:

   ```bash
   npm start
   ```

### Docker Installation

You can also run Gekko using Docker:

```bash
docker build -t gekko .
docker run -d --name gekko -p 3000:3000 gekko
```

See [installing Gekko using Docker](https://gekko.wizb.it/docs/installation/installing_gekko_using_docker.html) for more details.

### Platform-Specific Guides

- [Installing on Windows](https://gekko.wizb.it/docs/installation/installing_gekko_on_windows.html)
- [Configuring on a Server](https://gekko.wizb.it/docs/installation/configuring_gekko_on_a_server.html)

## Community & Support

Gekko has [a forum](https://forum.gekko.wizb.it/) that is the place for discussions on using Gekko, automated trading and exchanges. In case you rather want to chat in realtime about Gekko feel free to join the [Gekko Support Discord](https://discord.gg/26wMygt).

## Final

If Gekko helped you in any way, you can always leave me a tip at (BTC) 13r1jyivitShUiv9FJvjLH7Nh1ZZptumwW
