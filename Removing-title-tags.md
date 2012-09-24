Add this code snippet to your function.php file of your child theme.

`// dont output title field titles to page
add_filter('wlfw_before_title_output', 'wlfw_remove_page_title_h1s');`