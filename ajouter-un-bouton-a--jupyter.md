Afin de créer un nouveau bouton jupyter, vous devez tout ajouter le code suivant:

`        var handler = function () {`
            `var cell = Jupyter.notebook.get_cell(Jupyter.notebook.get_selected_cells_indices());`
            `simplify(cell);`
        `};`
        `console.log('hello world from jupyterDragon');`
        `var action = {`
            `icon: 'fa-comment-o', // a font-awesome class used on buttons, etc`
            `help    : 'Show an alert',`
            `help_index : 'zz',`
            `handler : handler`
        `};`
        `var prefix = 'jupyterDragon';`
        `var action_name = 'show-alert-usr';`

        `var full_action_name = Jupyter.actions.register(action, action_name, prefix); // returns 'my_extension:show-alert'`
        `Jupyter.toolbar.add_buttons_group([full_action_name]);`


