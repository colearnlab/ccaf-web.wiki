# CCAF: Classroom Collaborative Application Framework

Welcome to the ccaf-web wiki!

This wiki is intended to be a resource for both users and developers. It documents the tools' intended use and features, provides a shallow introduction to the codebase, and gives some history and context for the project.


## Introduction

CCAF began as part of [Dr. Emma Mercier's](https://www.emmamercier.com/) [CSTEPS](https://www.colearnlab.org/csteps) project in 2015, and was improved through 2016 and 2017 for [CSTEPS 2](https://www.colearnlab.org/csteps2). [Gregory Fabry](https://linkedin.com/in/gregoryfabry) created the first version of CCAF and worked on its shared drawing and activity logging features through early 2017; [Ian Wells](https://github.com/imwells) took over in May of that year, adding [Lu Lawrence's](https://www.luettamae.com/) teacher visualization tool and various other features.

## Software usage

### Installation

First, git-clone and enter the root directory:

    git clone https://github.com/colearnlab/ccaf-web.git
    cd ccaf-web

Install server dependencies:

    npm install

Copy some client libraries:

    cp fabric.js uuidv1.js public/lib/

TO DO: include instructions for setting up OAuth

Configure the server:

    cp .env.template .env
    vim .env

Edit `.env` to specify a default admin user.

While the CCAF client should work with any browser, we created it with Electron in mind because of its kiosk mode. Simply create an Electron project with its `resources/app/main.js` pointed at your server.

### Running

Start the server:
    
    npm run start

On CCAF's first run, sign in from a client using the default admin account you specified in `.env`. Once signed in, you may add other user accounts using the admin page. You may kill the server with Ctrl+C.

For convenience and logging, use `ccaf.sh` to start and stop the server: 

    ccaf.sh <start | stop | restart>

TO DO: teacher instructions, student instructions, admin instructions
TO DO: code map