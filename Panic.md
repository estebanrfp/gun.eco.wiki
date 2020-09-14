Please see [this GitHub repo](https://github.com/gundb/panic-server) for general documentation. (spanish)

## PANIC Test Quick Start Guide

### Initial Setup

Clone Gun, install dependencies and link globally:

```bash
cd <gun root>
npm install
npm link
```

### Addition Setup

Every time node packages change, you need to run the following:

```bash
cd node_modules/panic-client
npm link gun
```

### Running a PANIC Test

For example, if you want to run the test `load.js`:

```bash
cd <gun root>
npm run test test/panic/load.js
```

If:

- You see `Server error: Cannot find module 'gun'`; or
- The test `1) GUN has spawned!` fails (indicated by red color);

then go back to setup.

Feel free to jump on http://chat.gun.eco if you get stuck.