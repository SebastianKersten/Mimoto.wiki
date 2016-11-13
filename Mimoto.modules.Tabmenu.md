An example on how use the Tabmenu module within Mimoto.CMS:

    {%
        embed "MimotoCMS/components/modules/Tabmenu/Tabmenu.twig" with {
            id: 'your_tabmenu_name',
            tabs: [
                {
                    label: 'Panel #1',
                    panel_id: 'panel_1'
                },
                {
                    label: 'Panel #2',
                    panel_id: 'panel_2'
                },
                {
                    label: 'Panel #3',
                    panel_id: 'panel_3'
                }
            ]
        }
    %}
        {% block panels %}
            <div id="panel_1">
                 Content of panel #1
            </div>

            <div id="panel_2">
                 Content of panel #2      
            </div>

            <div id="panel_3">
                 Content of panel #3
            </div>
        {% endblock %}
    {% endembed %}