## Using Drush
To start a new Nuboot Radix subtheme, run this command

```drush radix "MyThemeName" --kit=https://github.com/NuCivic/radix-kit-nuboot/archive/master.zip```

**Important:** the Radix theme must be enabled for the command to work.

The new subtheme will be placed in to the /sites/all/themes/ directory, it will contain a few  files to get you started. 

## Manual subtheme creation

* Download the zip file
* Re-name the folder from 'radix-kit-nuboot-master' to your new theme name
* Update the .info file to also use your new theme name
* Place your theme into the sites/all/themes directory
* Navigate to the Appearance admin page, click 'Set Default' on your theme. Your theme will inherit the bootstrap/radix/nuboot_radix styles. Any styles you put in your theme will override the others.

## Colorizer
If you are going to use colorizer, the admin theme NEEDS to be the same as the default theme. You can edit the colorizer.css file itself or use the interface to change colors. These styles will trump all other styles in the theme.

## Best Practices
* When adding new styles, create new partial files based on the 'component' the styles are affecting (views, blocks, menus, etc.) Then import the new partial file to the *custom-screen.scss* file. This will keep things organized and easy to find for other team members. Reference: http://thesassway.com/beginner/how-to-structure-a-sass-project

* Write your media queries inline with the base styles. Do not create separate 'responsive' files or sections.