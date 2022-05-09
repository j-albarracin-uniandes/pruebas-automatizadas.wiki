codigo del test

```
/// <reference types="cypress" />

context("Actions", () => {

    Cypress.on('uncaught:exception', (err, runnable) => {
        return false;
      });

    beforeEach(() => {
      cy.visit("http://localhost:2368/ghost/#/signin");
      const email = "lf.cruz2@uniandes.edu.co";
      const password = "1098745959";
      cy.get("#ember7").type(email);
      cy.get("#ember9").type(password);
      cy.get("#ember11").click();
      cy.wait(1000)
    })

 it('PRUEBA #13 - Listar page y ordenar por publicados', () => {
        cy.get('.gh-nav-top').contains('Pages').click()
        cy.wait(1000)
        cy.url().should('eq', 'http://localhost:2368/ghost/#/pages')
        cy.get('.gh-canvas-header-content').contains('All pages').click()
        cy.wait(1000)
        cy.get('#ember-basic-dropdown-wormhole').contains('Published pages').click()
        cy.wait(1000)
        cy.url().should('eq', 'http://localhost:2368/ghost/#/pages?type=published')
        cy.get('.gh-list')
        cy.get('.gh-posts-list-item')
        cy.get('.gh-post-list-status').should('contain', 'Published')
        .and('not.contain', 'Draft')
        .and('not.contain', 'Scheduled')
    })

  })
```