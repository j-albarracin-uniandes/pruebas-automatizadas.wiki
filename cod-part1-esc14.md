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

 it('PRUEBA #14 - Editar pagina previamente creada y publicada', () => {
        cy.get('.gh-nav-top').contains('Pages').click()
        cy.wait(1000)
        cy.url().should('eq', 'http://localhost:2368/ghost/#/pages')
        cy.get('.gh-canvas-header-content').contains('All pages').click()
        cy.wait(1000)
        cy.get('#ember-basic-dropdown-wormhole').contains('Published pages').click()
        cy.wait(1000)
        cy.url().should('eq', 'http://localhost:2368/ghost/#/pages?type=published')

        const titulPagina = "pagina de prueba 1";
        const contenidoPagina = "contenido de pagina de prueba";
        cy.get('.gh-list').find('li').get('.gh-posts-list-item.gh-list-row').contains(titulPagina).click()
        cy.wait(1000)
        cy.url().should('contain', 'http://localhost:2368/ghost/#/editor/page')

        const titulPaginaEditado = titulPagina + " Editado";
        const contenidoPaginaEditado = contenidoPagina + " Editado";
        cy.get('.gh-koenig-editor-pane').get('textarea').clear().type(titulPaginaEditado)
        cy.get('.gh-koenig-editor-pane').get('.koenig-editor__editor-wrapper').clear().type(contenidoPaginaEditado)


        cy.get('.gh-editor-header').contains('Update').click()
        cy.get('.gh-publishmenu-dropdown').get('.gh-publishmenu-footer').contains('Update').click()
        cy.wait(1000)
        cy.get('.gh-body-fullscreen').get('.gh-notification-content').should('contain', 'Updated')
        cy.get('.gh-notification-actions').should('contain', 'View Page')
        const titulPaginaSepareted = titulPagina.replace(/ /g,"-")
        cy.get('.gh-notification-actions').find('a').should('have.attr', 'href').and('include', titulPaginaSepareted)
        cy.get('.gh-editor-header').contains('Pages').click()
        cy.wait(1000)
        cy.url().should('eq', 'http://localhost:2368/ghost/#/pages?type=published')

        cy.get('.gh-list').get('.gh-posts-list-item').get('.gh-post-list-status').should('contain', 'Published')
        .and('not.contain', 'Draft')
        .and('not.contain', 'Scheduled')
        cy.get('.gh-list').get('.gh-posts-list-item').get('.gh-content-entry-title').should('contain', titulPaginaEditado)
    })

  })
```