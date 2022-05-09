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

    it('PRUEBA #16 - Crear pagina dejarla en draf, volver a entrar editarla y publcarla', () => {
        cy.get('.gh-nav-top').contains('Pages').click()
        cy.wait(1000)
        cy.url().should('eq', 'http://localhost:2368/ghost/#/pages')
        cy.get('.gh-canvas-header-content').contains('New page').click()
        cy.wait(1000)
        cy.url().should('eq', 'http://localhost:2368/ghost/#/editor/page')
        const titulPagina = "pagina numero 2 inicia como draft";
        const contenidoPagina = "contenido de pagina de prueba inicia como draft";
        cy.get('.gh-koenig-editor-pane').get('textarea').type(titulPagina)
        cy.get('.gh-koenig-editor-pane').get('.koenig-editor__editor-wrapper').type(contenidoPagina)

        cy.get('.gh-editor-header').contains('Pages').click()
        cy.wait(1000)

        cy.get('.gh-canvas-header-content').contains('All pages').click()
        cy.wait(1000)
        cy.get('#ember-basic-dropdown-wormhole').contains('Draft pages').click()
        cy.wait(1000)
        cy.url().should('eq', 'http://localhost:2368/ghost/#/pages?type=draft')
        cy.get('.gh-list')
        cy.get('.gh-posts-list-item')
        cy.get('.gh-post-list-status').should('contain', 'Draft')
        .and('not.contain', 'Published')
        .and('not.contain', 'Scheduled')

        cy.get('.gh-list').find('li').get('.gh-posts-list-item.gh-list-row').contains(titulPagina).click()
        cy.wait(1000)
        cy.url().should('contain', 'http://localhost:2368/ghost/#/editor/page')

        const titulPaginaEditada = "pagina numero 2 finaliza como publicada";
        const contenidoPaginaEditada = "contenido de pagina de prueba finaliza como publicada";

        cy.get('.gh-koenig-editor-pane').get('textarea').clear().type(titulPaginaEditada)
        cy.get('.gh-koenig-editor-pane').get('.koenig-editor__editor-wrapper').clear().type(contenidoPaginaEditada)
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

        cy.get('.gh-editor-header').contains('Pages').click()
        cy.wait(1000)
        cy.url().should('eq', 'http://localhost:2368/ghost/#/pages?type=draft')

        cy.get('.gh-canvas-header-content').contains('Draft pages').click()
        cy.wait(1000)
        cy.get('#ember-basic-dropdown-wormhole').contains('Published pages').click()
        cy.wait(1000)
    })

  })
```