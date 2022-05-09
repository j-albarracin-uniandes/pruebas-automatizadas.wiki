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

   it('PRUEBA #15 - Agregar un tag a una pagina previamente creada y publicada, para hacer filtrado por este', () => {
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

        cy.get('.settings-menu-toggle').click()
        cy.wait(1000)
        cy.get('#tag-input').find('input').type(titulPagina)
        cy.get('.ember-power-select-option').click()
        cy.wait(1000)
        cy.get('.settings-menu-toggle').click()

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

        cy.get('.view-actions-bottom-row').contains('All tags').click()
        cy.wait(1000)
        cy.get('.ember-power-select-dropdown--active').find('ul').find('li').contains(titulPagina).click()
        cy.wait(1000)
        cy.url().should('eq', 'http://localhost:2368/ghost/#/pages?tag=pagina-de-prueba-1&type=published')
    })

  })
```