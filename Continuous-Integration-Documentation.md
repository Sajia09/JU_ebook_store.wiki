# Continuous Integration with GitHub Actions: A Brief Overview

Continuous Integration (CI) with GitHub Actions is a powerful approach to automating software
development workflows directly within the GitHub ecosystem. It enables teams to integrate code changes,
run tests, and deploy applications seamlessly, all from within their GitHub repositories. Here's a concise

### overview of CI with GitHub Actions:

### Key Features:

1. Native Integration: GitHub Actions is tightly integrated with GitHub repositories, allowing

### developers to define custom workflows directly within their codebase.

2. Workflow Automation: With GitHub Actions, developers can automate various tasks such as

### building, testing, and deploying applications based on predefined triggers and events.

3. Customizable Workflows: GitHub Actions workflows are highly customizable and can be tailored to

### fit the specific requirements of each project, enabling teams to define their CI processes with ease.

4. Diverse Ecosystem: GitHub Actions offers a wide range of pre-built actions and community-
contributed workflows, making it easy for developers to leverage existing tools and integrations to

### enhance their CI pipelines.

## Branch – Orthi

### Orthi_CI.yml



### testing-nodejs`

`name: orthi.js CI``
`on:``

`push:``
 `branches: [ "orthi" ]``

 `pull_request:``

 `branches: [ "orthi" ]``
`jobs:``

 `build:``
 `runs-on: ubuntu-latest``

 `strategy:``

`matrix:``
`node-version: [20.x]``



 `steps:``

`- uses: actions/checkout@v``
`- name: Use Node.js ${{ matrix.node-version }}``

 `uses: actions/setup-node@v``

 `with:``
 `node-version: ${{ matrix.node-version }}``

`- name: Install Backend Dependencies``
 `working-directory: ebook-server``

 `run: npm install``

`- name: Install Client Dependencies`
 `working-directory: ebook-client``

 `run: npm install``

### Report :
![image](https://github.com/Sajia09/JU_ebook_store/assets/113238836/ec51e9db-29ec-4ed7-9404-96b9d8043741)


## Branch – fariha

### fariha_ci.yml

# This workflow will do a clean installation of node dependencies, cache/restore them, build the source


### testing-nodejs

### name: fariha.js CI

### on:

### push:

### branches: [ "fariha" ]

### pull_request:

### branches: [ "fariha" ]

### jobs:

### build:

### runs-on: ubuntu-latest

### strategy:

### matrix:

### node-version: [20.x]

### # See supported Node.js release schedule at https://nodejs.org/en/about/releases/

### steps:

- uses: actions/checkout@v
- name: Use Node.js ${{ matrix.node-version }}

### uses: actions/setup-node@v

### with:

### node-version: ${{ matrix.node-version }}

- name: Install Backend Dependencies

### working-directory: ebook-server

### run: npm install

- name: Install Client Dependencies

### working-directory: ebook-client

### run: npm install


### Report :
![image](https://github.com/Sajia09/JU_ebook_store/assets/113238836/e0683c9f-13a9-414f-95a0-cb78bdb2f05a)


# Branch-tanzila

### tanzila1_ci.yml

# This workflow will do a clean installation of node dependencies, cache/restore them, build the source

### code and run tests across different versions of node

# For more information see: https://docs.github.com/en/actions/automating-builds-and-tests/building-and-

### testing-nodejs

### name: tanzila1.js CI

### on:

### push:

### branches: [ "tanzila1" ]

### pull_request:

### branches: [ "tanzila1" ]

### jobs:

### build:

### runs-on: ubuntu-latest

### strategy:

### matrix:

### node-version: [20.x]

### # See supported Node.js release schedule at https://nodejs.org/en/about/releases/

### steps:

- uses: actions/checkout@v
- name: Use Node.js ${{ matrix.node-version }}

### uses: actions/setup-node@v


### with:

### node-version: ${{ matrix.node-version }}

- name: Install Backend Dependencies

### working-directory: ebook-server

### run: npm install

- name: Install Client Dependencies

### working-directory: ebook-client

### run: npm install

Report :
![image](https://github.com/Sajia09/JU_ebook_store/assets/113238836/7b3a9dd9-7f1e-4555-98a1-f37c1628adae)


# Branch - Sajia

### name: sajia.js CI

### on:

### push:

### branches: [ "Sajia" ]

### pull_request:

### branches: [ "Sajia" ]

### jobs:

### build:

### runs-on: ubuntu-latest


### strategy:

### matrix:

### node-version: [20.x]

### # See supported Node.js release schedule at https://nodejs.org/en/about/releases/

### steps:

- uses: actions/checkout@v
- name: Use Node.js ${{ matrix.node-version }}

### uses: actions/setup-node@v

### with:

### node-version: ${{ matrix.node-version }}

- name: Install Backend Dependencies

### working-directory: ebook-server

### run: npm install

- name: Install Client Dependencies

### working-directory: ebook-client

### run: npm install

Report:
![image](https://github.com/Sajia09/JU_ebook_store/assets/113238836/4598f9fa-2396-4e02-8cd5-28b16533bdc5)


# Branch - master

### node.js.yml

# This workflow will do a clean installation of node dependencies, cache/restore them, build the source

### code and run tests across different versions of node

# For more information see: https://docs.github.com/en/actions/automating-builds-and-tests/building-and-

### testing-nodejs

### name: Node.js CI

### on:

### push:

### branches: [ "master" ]

### pull_request:

### branches: [ "master" ]

### jobs:

### build:

### runs-on: ubuntu-latest

### strategy:

### matrix:

### node-version: [20.9.0]

### # See supported Node.js release schedule at https://nodejs.org/en/about/releases/

### steps:

- uses: actions/checkout@v
- name: Use Node.js ${{ matrix.node-version }}

### uses: actions/setup-node@v

### with:

### node-version: ${{ matrix.node-version }}

### cache: 'npm'

### cache-dependency-path: ./ebook-client/package-lock.json

- run: git config --global url."git@github.com:".insteadOf git://github.com/
- run: npm install --legacy-peer-deps

### working-directory: ./ebook-client

- run: npm ci

### working-directory: ./ebook-client

- run: npm run build --if-present

### working-directory: ./ebook-client


Report:

![image](https://github.com/Sajia09/JU_ebook_store/assets/113238836/58ff8bde-e039-408c-8194-e941e93bbf60)

