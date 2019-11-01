The Rootstrap Panels module makes a custom panel class available for creating panels in a customize_register callback. 

For panels to be able to be nested, both parent and child panels need to use our custom class. The custom panel is implemented exactly like default customizer panels. A "panel" attribute is available for defining a panel's parent panel. 

```
use Rootstrap_Custom_Panel;
use WP_Customize_Manager;

add_action('customize_register', function(WP_Customize_Manager $manager) {

    $manager->add_panel( new Rootstrap_Custom_Panel( $manager, 'top_level_panel', [
        'title' => 'Top Level',
    ]));

    $manager->add_panel( new Rootstrap_Custom_Panel( $manager, 'second_level_panel', [
        'title' => __( 'Second Level Panel' ),
        'panel' => 'top_level_panel',
    ]));
});

```