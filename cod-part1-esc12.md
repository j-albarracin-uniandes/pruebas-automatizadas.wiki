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

    it('PRUEBA #12 - Crear pagina nueva y publicarla', () => {
        cy.get('.gh-nav-top').contains('Pages').click()
        cy.wait(1000)
        cy.url().should('eq', 'http://localhost:2368/ghost/#/pages')
        cy.get('.gh-canvas-header-content').contains('New page').click()
        cy.wait(1000)
        cy.url().should('eq', 'http://localhost:2368/ghost/#/editor/page')
        const titulPagina = "pagina de prueba 1";
        const contenidoPagina = "contenido de pagina de prueba";
        cy.get('.gh-koenig-editor-pane').get('textarea').type(titulPagina)
        cy.get('.gh-koenig-editor-pane').get('.koenig-editor__editor-wrapper').type(contenidoPagina)
        cy.get('.gh-editor-header').contains('Publish').click()
        cy.wait(1000)
        cy.get('.gh-publishmenu-dropdown').contains('Set it live now').click()
        cy.wait(1000)
        cy.get('.gh-publishmenu-dropdown').get('.gh-publishmenu-footer').contains('Publish').click()
        cy.wait(1000)
        cy.get('.gh-body-fullscreen').get('.gh-notification-content').should('contain', 'Published')
        cy.get('.gh-notification-actions').should('contain', 'View Page')
        const titulPaginaSepareted = titulPagina.replace(/ /g,"-")
        cy.get('.gh-notification-actions').find('a').should('have.attr', 'href').and('include', titulPaginaSepareted)
    })
  })
```