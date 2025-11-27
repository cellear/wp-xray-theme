# WP X-Ray Theme

A minimal WordPress theme designed to visually demonstrate the structure of WordPress's theming system through colored borders and labels. Like an X-ray for your site, this theme reveals the underlying template hierarchy, making it easy to understand how WordPress templates, posts, and widget areas are organized and displayed.

## Project History

This theme originated as a tangent project during development of [wp4bd](https://github.com/cellear/wp4bd) (a system for using WordPress themes with Backdrop CMS). While working on WordPress theme integration with Backdrop, it became clear that a visual reference theme would be valuable for understanding WordPress's template hierarchy, especially when comparing it to Backdrop's structure.

The theme was initially created to help debug and understand how WordPress handles templates, the loop, and widget areas. It has since evolved into a standalone educational tool that can benefit anyone learning WordPress theming.

**Status**: This is an independent project that will be actively developed once the wp4bd project is complete. Currently in early development phase.

## What This Theme Does

WP X-Ray uses visual indicators (colored borders and labels) to show:

### Template Files (Solid Colored Borders)
- **Header** (red) - `header.php` template
- **Content Loop Area** (blue) - `index.php` main loop area
- **Sidebar** (orange) - `sidebar.php` widget area
- **Footer** (teal) - `footer.php` template

### Posts (Dashed Purple Borders)
- Individual posts within the loop
- Shows where `the_post()` content appears
- Demonstrates WordPress's loop structure

### Template Hierarchy
- Visual representation of how WordPress template files work together
- Shows the relationship between `header.php`, `index.php`, `sidebar.php`, and `footer.php`
- Demonstrates the WordPress loop and post structure

## Current Status

### ✅ Working
- Theme installation and activation
- Visual outlines for all template areas
- Post loop visualization
- Full WordPress theme support (thumbnails, HTML5, etc.)
- Responsive design

### 🚧 In Progress / TODO
- Additional template file support (single.php, page.php, archive.php, etc.)
- Widget area visualization
- Template hierarchy documentation
- Enhanced post labeling
- Example content/demo setup

### 📋 Future Plans
- Support for all WordPress template files
- Template hierarchy visual guide
- Widget area inspector
- Developer mode toggle (show/hide outlines)
- Integration examples
- Documentation site with examples

## Installation

1. **Download or clone** this theme into your WordPress site's `wp-content/themes` directory:
   ```bash
   cd /path/to/wordpress/wp-content/themes
   git clone https://github.com/cellear/wp-xray-theme.git wp-ray
   ```

2. **Activate the theme**:
   - Navigate to `Appearance > Themes` in your WordPress admin
   - Find "WP X-Ray" in the theme list
   - Click "Activate"

3. **Add content**:
   - Create some posts
   - Add widgets to the sidebar
   - The visual outlines will appear automatically

## Requirements

- WordPress 4.9 or higher
- PHP 7.0 or higher (standard WordPress requirements)

## File Structure

```
wp-ray/
├── style.css          # Theme stylesheet with header and visual outlines
├── functions.php      # Theme functions and setup
├── index.php          # Main template (loop)
├── header.php         # Header template
├── sidebar.php        # Sidebar template
├── footer.php         # Footer template
├── README.md          # This file
├── LICENSE            # GPL v2
└── .gitignore         # Git ignore rules
```

## Technical Details

### Theme Header
The `style.css` file contains the WordPress theme header with:
- Theme name: "WP X-Ray"
- Text domain: `wp-ray`
- Full GPL v2 license

### Template Files
- **header.php**: Site header with title and description
- **index.php**: Main loop template showing posts
- **sidebar.php**: Sidebar widget area
- **footer.php**: Site footer

### Styling
The CSS uses:
- CSS `::before` pseudo-elements for template labels
- Color-coded borders for visual distinction
- Responsive design for mobile devices
- Minimal styling to keep focus on structure

### Functions
- `wp_ray_enqueue_styles()`: Enqueues the theme stylesheet
- `wp_ray_theme_support()`: Adds WordPress theme support features

## Use Cases

### Educational
- **Theme development training**: See exactly where template files are used
- **WordPress migration**: Understand differences from other CMSs
- **Template hierarchy learning**: Visualize how WordPress chooses templates

### Development
- **Debugging**: Quickly identify which template file is rendering
- **Testing**: Verify template usage and structure
- **Documentation**: Create visual documentation of site structure

## Contributing

Contributions are welcome! This project is in early development and there are many opportunities to help:

- Add support for more template files (single.php, page.php, etc.)
- Enhance widget area visualization
- Improve documentation
- Test with various WordPress configurations
- Report bugs and suggest features

### Development Setup

1. Clone the repository
2. Install in a WordPress development site
3. Make changes
4. Test thoroughly
5. Submit a pull request

## Known Issues

- Currently only supports basic template files (header, index, sidebar, footer)
- Additional template files (single.php, page.php, etc.) need to be added
- Widget areas could be more visually distinct

## License

GPL v2 or later (same as WordPress)

## Credits

Created as part of the [wp4bd](https://github.com/cellear/wp4bd) project development. Will be maintained as an independent project.

## Support

- **Issues**: Report bugs and request features via GitHub Issues
- **Documentation**: See inline code comments and this README
- **WordPress Community**: This theme follows WordPress coding standards

---

**Note**: This theme is designed for development and educational purposes. While it can be used on production sites, the visual outlines are intended to help understand structure rather than provide a polished user experience.

