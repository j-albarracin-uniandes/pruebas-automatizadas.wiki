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

    it.only('PRUEBA #20 - Elimina pagina previamente creada', () => {
        cy.get('.gh-nav-top').contains('Pages').click()
        cy.wait(1000)
        cy.url().should('eq', 'http://localhost:2368/ghost/#/pages')
        cy.get('.gh-canvas-header-content').contains('All pages').click()
        cy.wait(1000)
        cy.get('#ember-basic-dropdown-wormhole').contains('Published pages').click()
        cy.wait(1000)
        cy.url().should('eq', 'http://localhost:2368/ghost/#/pages?type=published')

        const titulPagina = "pagina de prueba 1";

        cy.get('.view-actions-bottom-row').contains('All tags').click()
        cy.wait(1000)
        cy.get('.ember-power-select-dropdown--active').find('ul').find('li').contains(titulPagina).click()


        cy.get('.gh-list').find('li').get('.gh-posts-list-item.gh-list-row').contains(titulPagina).click()
        cy.wait(1000)
        cy.url().should('contain', 'http://localhost:2368/ghost/#/editor/page')
        cy.get('.settings-menu-toggle').click()

        cy.get('.settings-menu-content').find('form').find('button').get('.settings-menu-delete-button').click()
        cy.wait(1000)
        cy.get('.modal-content').get('.modal-footer').get('.gh-btn.gh-btn-red.gh-btn-icon.ember-view').find('span').click({ force: true })
    })


  })
```