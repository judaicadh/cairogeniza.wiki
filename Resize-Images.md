This is the command you use when you want to resize Tiff images and make them usable for the Zooniverse project builder. 

A few things to note. 
*  This should be run on the command line
*  ImageMagick should be installed
*  */*.tif - denotes the file structure. You can make this as complicated as you want. 
*  extent=600KB- You can change the extent=600KB variable, HOWEVER, please don't do this for Zooniverse. Everything must be under 1mb or 600kb depending. This command ensures that happens
*  -resize 50% - resize to scale the image by 50%. Do not change unless you know what you are doing. 

`ls */*.tif | xargs -I {} convert {} -define jpeg:extent=600KB -resize 50% -strip {}.jpg`