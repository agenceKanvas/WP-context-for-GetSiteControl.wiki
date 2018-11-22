Welcome to the WP-context-for-GetSiteControl wiki!

#Using the filters# 

There are actually 2 filters in this plugin.

The first one, **wpgsc_posttypes** let you add the tags to other post types. Let's say you have a post type names "portfolio" and you want to add the tags, add this to your functions.php : 

    add_filter( 'wpgsc_posttypes', 'kanvas_posttype_gsc' );
    function kanvas_posttype_gsc( $posttype ){
	    $posttype[] = 'portfolio';
	    return $posttype;
    }


The second one, **wpgsc_array**, let you modify the tags that will be used. 

### Informations ### 

More filters will be added to the plugin. It was first developped for [Marsactu.fr](https://Marsactu.fr) , an online news website.