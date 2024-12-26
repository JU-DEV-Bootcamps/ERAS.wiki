To automate the process of build and deploy different environments the tools to be used are the next ones:

* Github Actions (as our code is in github)
* Docker Hub
* Docker and Docker Compose

CI/CD structure

> ERAS
> > .github
> > > workflows
> > > >  main.yml

> > ERAS-BE
> > > dockerfile

> > ERAS-FE
> > > dockerfile

> > docker-compose.yml