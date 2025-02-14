# README #

This README would normally document whatever steps are necessary to get your application up and running.

### What is this repository for? ###

* Quick summary
* Version
* [Learn Markdown](https://bitbucket.org/tutorials/markdowndemo)

### How do I get set up? ###

* Summary of set up
* Configuration
* Dependencies
* Database configuration
* How to run tests
* Deployment instructions

### Contribution guidelines ###

* Writing tests
* Code review
* Other guidelines

### Who do I talk to? ###

* Repo owner or admin
* Other community or team contact

### Variable File(s) ###

#### roles/fog/defaults/main.yml ####
* fog_version: 1.5.9
* fog_base_dir: /opt/fog
* fog_language: en
* fog_db_host: localhost
* fog_db_name: fog
* fog_db_user: fog_user
* fog_admin_user: admin

#### roles/fog/vault/secrets.yml ####
Use this command to encrypt the secects file: ansible-vault encrypt roles/fog/vault/secrets.yml

* vault_db_root_password: 'secure_root_password'
* vault_db_password: 'secure_db_password'
* vault_fog_admin_password: 'secure_admin_password'