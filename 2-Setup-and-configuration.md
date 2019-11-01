Bind the Rootstrap Panels Manager within a Hybrid\Tools\ServiceProvider class. 

Example Provider:

```
<?php
use Hybrid\Tools\ServiceProvider;
use Rootstrap\Rootstrap;
use Rootstrap\Panels\Manager as RootstrapPanels;

/**
 * Rootstrap service provider.
 *
 * @since  1.0.0
 * @access public
 */
class RootstrapProvider extends ServiceProvider {

    /**
     * Register classes and bind to the container
     *
     * @since  1.0.0
     * @access public
     * @return void
     */
    public function register() {

        /**
         * Rootstrap Core
         */
        $this->app->singleton( 'rootstrap', 
            new Rootstrap() 
        );

        /**
         * Rootstrap Panels
         */
        $this->app->singleton( 'rootstrap/panels',
            new RootstrapPanels()
        );             
    }

    /**
     * Boot Modules
     *
     * @since  1.0.0
     * @access public
     * @return void
     */
    public function boot() {
        $this->app->resolve('rootstrap')->boot();
        $this->app->resolve('rootstrap/panels')->boot();
    }
}

```
The custom panels class will then be available in customize_register. 
