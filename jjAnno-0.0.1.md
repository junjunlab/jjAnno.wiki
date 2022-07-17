## Introduction

In fact, adding multiple different annotations (**text, segment, rect, points, images** and so on) beside the plot is needed. But we do not want to spend much time ,energy and code to render our raw figures. The **Ai**`(Artificial Intelligence)` is a good choice for you to produce a complex plot but **without much accuracy**.

Here I provide a package **jjAnno** that you can add different annotaions including **point**, **text**, **rect**, **segemnt**, **image** beside or inside the plot. This will be **save your much time and cost** to make a complex figure.

---

> The following figures show the different annotations:

![](https://files.mdnice.com/user/15573/f35d6e50-59a8-4fb3-a5c9-de04b361c274.png)

## Installation

```R
# install.packages("devtools")
devtools::install_github("junjunlab/jjAnno")

library(jjAnno)
```

**note:**

> You should **turn off the clip** for your plot

```R
coord_cartesian(clip = 'off')
```

## useMyCol

This function provides **ArchR** package's colors to plot.

Show all palettes:

```R
# show all plattes
useMyCol(showAll = T)

# [1] "stallion"     "stallion2"    "calm"         "kelly"        "bear"         "ironMan"
# [7] "circus"       "paired"       "grove"        "summerNight"  "zissou"       "darjeeling"
# [13] "rushmore"     "captain"      "horizon"      "horizonExtra" "blueYellow"   "sambaNight"
# [19] "solarExtra"   "whitePurple"  "whiteBlue"    "comet"        "greenBlue"    "beach"
# [25] "coolwarm"     "fireworks"    "greyMagma"    "fireworks2"   "purpleOrange"
```

Draw these colors:

```R
# plot colors
show_col(useMyCol('stallion',20))
```

![](https://files.mdnice.com/user/15573/4e31d425-5115-44d9-aa78-c21e3001ab8c.png)

```R
# ironMan
show_col(useMyCol('ironMan',15))
```

![](https://files.mdnice.com/user/15573/4fc4fa12-1ec9-45be-b2af-292b0ed08656.png)

```R
# whitePurple
show_col(useMyCol('whitePurple',9))
```

![](https://files.mdnice.com/user/15573/e8b67a93-de8b-4e31-b2c7-0dacd7262e69.png)

## annoPoint

This function can be used to add some **points annotations** beside the plot or in plot.

### test data

Let's make a test data:

```R
df <- data.frame(x = 1:10,y = sample(1:10,10),
                 x1 = LETTERS[1:10])
```

Make a simple plot:

```R
library (ggplot2)

p <-
  ggplot(df, aes(x,x1)) +
  geom_point(aes(size = x,color = x,alpha = x)) +
  theme_bw(base_size = 14) +
  scale_x_continuous(breaks = seq(1,10,1)) +
  # scale_y_continuous(breaks = seq(1,10,1)) +
  scale_color_gradient(low = 'grey50',high = '#339933',name = '') +
  coord_cartesian(clip = 'off') +
  theme(aspect.ratio = 1,
        plot.margin = margin(t = 1,r = 1,b = 1,l = 1,unit = 'cm'),
        axis.text.x = element_text(vjust = unit(-1.5,'native')),
        legend.position = 'left') +
  xlab('') + ylab('')

p
```

![](https://files.mdnice.com/user/15573/c5879447-2d56-46ef-810b-62a99f2f522f.png)

Or we can use test data in this package:

```R
data(p)
```

### annotate plot

Now we can use **annoPoint** to add points in our plot.

Default is the top position:

```R
# default plot
annoPoint(object = p,
          annoPos = 'top',
          xPosition = c(1:10))
```

![](https://files.mdnice.com/user/15573/6d305c5f-bd03-4d30-88d0-43880bb6f2fd.png)

We can define **multiple yPosition**:

```R
# specify yPosition
annoPoint(object = p,
          annoPos = 'top',
          xPosition = c(1:10),
          yPosition = rep(c(2,4,2,6,4),each = 2))
```

![](https://files.mdnice.com/user/15573/ff6f2e64-6ec6-41f1-9c7c-3542ccf6d80d.png)

Add to **right**:

```R
# add right
annoPoint(object = p,
          annoPos = 'right',
          yPosition = c(1:10))
```

![](https://files.mdnice.com/user/15573/4d3be495-eb88-41c6-bca7-85791f687cae.png)

Add to **left**:

```R
# left
annoPoint(object = p,
          annoPos = 'left',
          yPosition = c(1:10))
```

![](https://files.mdnice.com/user/15573/a035e4e6-6e25-43be-8a6e-349395b67990.png)

We can **supply xPosition to ajust** a suitable position:

```R
# supply xPosition to ajust
annoPoint(object = p,
          annoPos = 'right',
          yPosition = c(1:10),
          xPosition = 0.3)
```

![](https://files.mdnice.com/user/15573/01fae709-1630-47e6-8aaa-220e1eb8d6c0.png)

**Change point size and shape**:

```R
# change point size and shape
annoPoint(object = p,
          annoPos = 'top',
          xPosition = c(1:10),
          ptSize = 2,
          ptShape = 25)
```

![](https://files.mdnice.com/user/15573/c43baf5b-4f6c-4a4f-adc2-ce07b8866b48.png)

You can also **add multiple annotations**:

```R
# add multiple annotations
p1 <- annoPoint(object = p,
                annoPos = 'top',
                xPosition = c(1:10),
                ptSize = 2,
                ptShape = 25)

annoPoint(object = p1,
          annoPos = 'right',
          yPosition = c(1:10),
          ptSize = 2,
          ptShape = 23)
```

![](https://files.mdnice.com/user/15573/917e71b9-f2dc-4642-909d-22cfce248042.png)

## annoRect

This function can be used to add some **rects annotations** beside the plot or in plot.

Simple annotation:

```R
# default plot
annoRect(object = p,
         annoPos = 'top',
         xPosition = c(1:10))
```

![](https://files.mdnice.com/user/15573/de87ce00-a4db-4304-b364-c5456ee09413.png)

You can **adjust the yPosition**:

```R
# adjust yPosition
annoRect(object = p,
         annoPos = 'top',
         xPosition = c(1:10),
         yPosition = c(11,11.5))
```

![](https://files.mdnice.com/user/15573/d794c05c-8e51-474b-a527-444028fc66ed.png)

Change **color alpha**:

```R
# change color alpha
annoRect(object = p,
         annoPos = 'top',
         xPosition = c(1:10),
         yPosition = c(11,11.5),
         alpha = 0.5)
```

![](https://files.mdnice.com/user/15573/9150584a-24fd-4e16-b32e-cde05759da18.png)

Set **rect width**:

```R
# adjust rectWidth
annoRect(object = p,
         annoPos = 'top',
         xPosition = c(1:10),
         yPosition = c(11,11.5),
         rectWidth = 0.9)
```

![](https://files.mdnice.com/user/15573/ba2ce301-12d7-4034-b3cd-dbed56686513.png)

Change **rect color and fill**:

```R
# change rect color and fill
annoRect(object = p,
         annoPos = 'top',
         xPosition = c(1:10),
         yPosition = c(11,11.5),
         rectWidth = 0.9,
         pCol = rep('black',10),
         pFill = rep('grey80',10))
```

![](https://files.mdnice.com/user/15573/8e8ca72d-8b6f-4467-bde4-2a094031b769.png)

Change **rect lty and lwd**:

```R
# change rect lty and lwd
annoRect(object = p,
         annoPos = 'top',
         xPosition = c(1:10),
         yPosition = c(11,11.5),
         rectWidth = 0.9,
         pCol = rep('black',10),
         pFill = rep('grey80',10),
         lty = 'dashed',
         lwd = 2)
```

![](https://files.mdnice.com/user/15573/7bc02fb3-1878-419a-b618-ecdee8cfc5dc.png)

Add only **partial annotations**:

```R
# only add some annotations
annoRect(object = p,
         annoPos = 'top',
         xPosition = c(1,3,5,7,9),
         yPosition = c(11,11.5))
```

![](https://files.mdnice.com/user/15573/3ed18009-91c4-4c56-acd5-258919f7fe6e.png)

Supply your **own coordinates** to annotate:

```R
# supply your own coordinates to annotate
annoRect(object = p,
         annoPos = 'top',
         annoManual = T,
         xPosition = list(c(1,6),
                          c(5,10)),
         yPosition = c(11,11.5),
         pCol = rep('black',2),
         lty = 'solid',
         lwd = 2)
```

![](https://files.mdnice.com/user/15573/6621f270-d971-4c02-9750-6086a56f225d.png)

You can supply **multiple yPosition in list**:

```R
# multiple yPosition
annoRect(object = p,
         annoPos = 'top',
         annoManual = T,
         xPosition = list(c(1,6),
                          c(5,10)),
         yPosition = list(c(11,11.5),
                          c(11.5,12)),
         pCol = rep('black',2),
         lty = 'solid',
         lwd = 2)
```

![](https://files.mdnice.com/user/15573/47bcbf7e-91c8-4294-8fc4-3af6f94c7af2.png)

Add to **right**:

```R
# add to right
annoRect(object = p,
         annoPos = 'right',
         yPosition = c(1:10),
         xPosition = c(10.5,11),
         rectWidth = 0.8)
```

![](https://files.mdnice.com/user/15573/ab4d48b2-a677-406e-a041-51d63c2c9706.png)

Add **multiple annotations**:

```R
# add multiple
p1 <- annoRect(object = p,
               annoPos = 'top',
               xPosition = c(1:10),
               yPosition = c(11,11.5),
               rectWidth = 0.9,
               pCol = rep('black',10),
               pFill = rep('grey80',10),
               lty = 'dashed',
               lwd = 2)

# add second annotation
p2 <- annoRect(object = p1,
               annoPos = 'right',
               yPosition = c(1:10),
               xPosition = c(10.5,11),
               rectWidth = 0.8)

# add third annotation
annoRect(object = p2,
         annoPos = 'top',
         xPosition = c(1:10),
         yPosition = c(11.8,12.3),
         rectWidth = 0.8)
```

![](https://files.mdnice.com/user/15573/0d395f54-a8f6-4ce1-976d-de6bc3212fc1.png)

### add GO plot with annotation

Load test data:

```R
data(pgo)

pgo
```

![](https://files.mdnice.com/user/15573/e60ce3ff-800c-460b-955f-ddbb653e65bd.png)

Here is the plot code:

```R
# Plot
pgo <-
ggplot(df1,aes(x = log10PValue,y = Term)) +
  geom_point(aes(size = log10PValue,
                 color = log10PValue)) +
  scale_color_gradient2(low = 'blue',mid = 'green',high = 'red',
                        name = '',midpoint = 2.1) +
  scale_y_discrete(position = 'right') +
  scale_x_continuous(breaks = seq(0,2.8,0.4),limits = c(0,2.8)) +
  theme_grey(base_size = 14) +
  theme(legend.position = 'left',
        plot.margin = margin(t = 1,r = 1,b = 1,l = 1,unit = 'cm'),
        aspect.ratio = 2.5
        ) +
  coord_cartesian(clip = 'off') +
  ylab('')
```

### annotate

Add **15 rects**:

```R
# another example annotation GO terms
annoRect(object = pgo,
         annoPos = 'right',
         yPosition = c(1:15),
         pCol = rep('transparent',15),
         pFill = rep(c('#F5F0BB','#C4DFAA','#90C8AC'),each = 5),
         xPosition = c(3,10),
         rectWidth = 1)
```

![](https://files.mdnice.com/user/15573/a1969c65-e662-4a59-b63b-e7672a5efb5a.png)

Supply own coordinates to add`(3 rects)`:

```R
# annotate mannually
annoRect(object = pgo,
         annoPos = 'right',
         annoManual = T,
         xPosition = c(3,10),
         yPosition = list(c(0.5,5.5,10.5),
                          c(5.5,10.5,15.5)),
         pCol = rep('black',3),
         pFill = c('#F5F0BB','#C4DFAA','#90C8AC'))
```

![](https://files.mdnice.com/user/15573/26f45a5b-5c70-48b0-bdee-575c819b3077.png)

## annoSegment

This function can be used to add some **segments annotations** beside the plot or in plot.

Simple annotation:

```R
# default plot
annoSegment(object = p,
            annoPos = 'top',
            xPosition = c(1:10))
```

![](https://files.mdnice.com/user/15573/3bf4c14b-aa71-432d-9edc-10f6b9dc8a08.png)

Adjust **rectWidth**:

```R
# adjust rectWidth
annoSegment(object = p,
            annoPos = 'top',
            xPosition = c(1:10),
            segWidth = 0.8)
```

![](https://files.mdnice.com/user/15573/19f578af-f6b2-4892-aa9f-f467b7bd7c5d.png)

Add segments **with arrow**:

```R
library(ggplot2)

# add segments with arrow
annoSegment(object = p,
            annoPos = 'top',
            xPosition = c(1:10),
            segWidth = 0.9,
            lwd = 1,
            mArrow = arrow(ends = 'both',
                           length = unit(0.2,'cm'),
                           type = 'closed'))
```

![](https://files.mdnice.com/user/15573/02360883-77b9-46a9-b82b-35557fbc2a5b.png)

Change rect color and fill:

```R
# change rect color and fill
annoSegment(object = p,
            annoPos = 'top',
            xPosition = c(1:10),
            segWidth = 0.8,
            pCol = useMyCol('horizon',10))
```

![](https://files.mdnice.com/user/15573/cf0d39af-db00-48a9-b158-f5c0194e4244.png)

Add segments **with branch**:

```R
# add branch
annoSegment(object = p,
            annoPos = 'top',
            xPosition = c(1:10),
            segWidth = 0.8,
            addBranch = T,
            lwd = 4)
```

![](https://files.mdnice.com/user/15573/3d8b4693-2c69-489a-96e2-67d59a7af2ec.png)

**Change branch direction**:

```R
# change branch direction
annoSegment(object = p,
            annoPos = 'top',
            xPosition = c(1:10),
            segWidth = 0.8,
            addBranch = T,
            lwd = 4,
            branDirection = -1)
```

![](https://files.mdnice.com/user/15573/6c22aa30-d03e-4dca-acc0-e6879bc2c0af.png)

Add to **botomn**:

```R
# add to botomn
annoSegment(object = p,
            annoPos = 'botomn',
            xPosition = c(1:10),
            segWidth = 0.8,
            addBranch = T,
            lwd = 4)
```

![](https://files.mdnice.com/user/15573/7fe8c609-c925-4237-a9f4-b9e22beb37d7.png)

Add to **right**:

```R
# add to right
annoSegment(object = p,
            annoPos = 'right',
            yPosition = c(1:10),
            segWidth = 0.8,
            addBranch = T,
            lwd = 4,
            branDirection = -1)
```

![](https://files.mdnice.com/user/15573/3f37d65d-2aed-4b56-a49a-d2f1b8a0f0f7.png)

Add **branch with arrow**:

```R
# add to botomn and make branch taged with arrow
annoSegment(object = p,
            annoPos = 'botomn',
            xPosition = c(1:10),
            segWidth = 0.8,
            addBranch = T,
            lwd = 3,
            bArrow = arrow(length = unit(0.2,'cm'),
                           ends = 'last'))
```

![image](https://user-images.githubusercontent.com/64965509/179401256-df432196-8ef1-4c76-afe4-5a169d37d7b4.png)

**Add text label**:

```R
# add text label
annoSegment(object = p,
            annoPos = 'top',
            xPosition = c(1:10),
            segWidth = 0.8,
            addBranch = T,
            lwd = 4,
            branDirection = -1,
            addText = T,
            textLabel = paste0('anno',1:10,sep = ''),
            textRot = 0,
            textSize = 15)
```

![](https://files.mdnice.com/user/15573/62860e64-34a5-494f-8b1c-323fae9fac92.png)

Add **text space** relative to segments:

```R
# add text space from segments
annoSegment(object = p,
            annoPos = 'top',
            xPosition = c(1:10),
            segWidth = 0.8,
            addBranch = T,
            lwd = 4,
            branDirection = -1,
            addText = T,
            textLabel = paste0('anno',1:10,sep = ''),
            textRot = 45,
            textSize = 15,
            textHVjust = 0.5)
```

![](https://files.mdnice.com/user/15573/4390d194-9fb4-4a4e-b996-81c84c6c826f.png)

**Change text color**:

```R
# change text color
annoSegment(object = p,
            annoPos = 'top',
            xPosition = c(1:10),
            segWidth = 0.8,
            addBranch = T,
            lwd = 4,
            branDirection = -1,
            addText = T,
            textLabel = paste0('anno',1:10,sep = ''),
            textRot = 45,
            textSize = 15,
            textHVjust = 0.5,
            textCol = rep('grey50',10))
```

![](https://files.mdnice.com/user/15573/1a865852-3854-4c75-8f9a-1e890e5162f1.png)

Change **segments yPosition**:

```R
# change yPosition
annoSegment(object = p,
            annoPos = 'top',
            xPosition = c(1:10),
            segWidth = 0.8,
            pCol = useMyCol('horizon',10),
            yPosition = 5)
```

![](https://files.mdnice.com/user/15573/4f9c0d78-6c86-41c4-ae35-bcb732359a60.png)

Supply your **own coordinates** to annotate:

```R
# supply your own coordinates to annotate
annoSegment(object = p,
            annoPos = 'top',
            annoManual = T,
            xPosition = list(c(1,6),
                             c(5,10)),
            yPosition = 11,
            pCol = c('green','orange'))
```

![](https://files.mdnice.com/user/15573/8ff9ec77-b22d-4f46-8a84-f3164b85f010.png)

Add branch to plot:

```R
# add branch to plot
annoSegment(object = p,
            annoPos = 'top',
            annoManual = T,
            addBranch = T,
            lwd = 3,
            segWidth = 0.5,
            xPosition = list(c(1,6),
                             c(5,10)),
            yPosition = c(11,11),
            pCol = c('green','orange'),
            branDirection = -1)
```

![](https://files.mdnice.com/user/15573/a080b3fc-29c9-4184-9489-9c94e68dc3c1.png)

Add to **right**:

```R
# add to right
annoSegment(object = p,
            annoPos = 'right',
            yPosition = c(1:10),
            segWidth = 0.8)
```

![](https://files.mdnice.com/user/15573/8addbc22-bfb4-4ff3-a139-b3d682707635.png)

Annotate GO plot with segments:

```R
# annotate mannually
annoSegment(object = pgo,
            annoPos = 'left',
            annoManual = T,
            xPosition = rep(-0.15,3),
            yPosition = list(c(1,6,11),
                             c(5,10,15)),
            pCol = c('#F5F0BB','#C4DFAA','#90C8AC'),
            segWidth = 1)
```

![](https://files.mdnice.com/user/15573/ae4071c6-4d68-4586-be93-e1d2fad69aca.png)

## annoImage

This function can be used to add some **images annotations** beside the plot or in plot.

**Load images:**

```R
img1 <- system.file("extdata/animal-img/", "1.jpg", package = "jjAnno")
img2 <- system.file("extdata/animal-img/", "2.jpg", package = "jjAnno")
img3 <- system.file("extdata/animal-img/", "3.jpg", package = "jjAnno")
img4 <- system.file("extdata/animal-img/", "4.jpg", package = "jjAnno")
img5 <- system.file("extdata/animal-img/", "5.jpg", package = "jjAnno")
img6 <- system.file("extdata/animal-img/", "6.jpg", package = "jjAnno")
img7 <- system.file("extdata/animal-img/", "7.jpg", package = "jjAnno")
img8 <- system.file("extdata/animal-img/", "8.jpg", package = "jjAnno")
img9 <- system.file("extdata/animal-img/", "9.jpg", package = "jjAnno")
img10 <- system.file("extdata/animal-img/", "10.jpg", package = "jjAnno")

imgs <- c(img1,img2,img3,img4,img5,img6,img7,img8,img9,img10)
```

Simple annotation:

```R
# add legend
annoImage(object = p,
          annoPos = 'top',
          xPosition = c(1:10),
          images = imgs,
          yPosition = c(11,12))
```

![](https://files.mdnice.com/user/15573/1c71347c-b7b0-4ed2-b08a-f7175f06f8e5.png)

Ajust **width**:

```R
# change width
annoImage(object = p,
          annoPos = 'top',
          xPosition = c(1:10),
          images = imgs,
          yPosition = c(11,11.8),
          segWidth = 0.8)
```

![](https://files.mdnice.com/user/15573/aea20aad-7557-4d5c-8c50-d8161ff3d146.png)

Add to **right**:

```R
# add to right
annoImage(object = p,
          annoPos = 'right',
          yPosition = c(1:10),
          images = imgs,
          xPosition = c(11,11.8),
          segWidth = 0.8)
```

![](https://files.mdnice.com/user/15573/6ae3d309-c576-4473-a7e9-66a0f5645501.png)

Add to **botomn**:

```R
# add to botomn
annoImage(object = p,
          annoPos = 'botomn',
          xPosition = c(1:10),
          images = imgs,
          yPosition = c(-1.2,-0.4),
          segWidth = 0.8)
```

![](https://files.mdnice.com/user/15573/10b3b3d4-ecb9-4f9b-8cb9-65582d47996c.png)

Annotate **manually**:

```R
# annotate manually
annoImage(object = p,
          annoPos = 'right',
          yPosition = list(c(1:10),
                           c(1:10)),
          images = imgs,
          annoManual = T,
          xPosition = list(rep(c(11,11.8),each = 5),
                           rep(c(11.8,12.6),each = 5)),
          segWidth = 0.8)
```

![](https://files.mdnice.com/user/15573/372f54f5-8206-4802-bdf6-dbba9c61169f.png)

## annoLegend

This function can be used to add some **legend annotations** beside the plot or in plot.

Simple annotation:

```R
# add legend
annoLegend(object = p,
           labels = paste('legend ',1:5),
           pch = 21,
           col = 'black',
           fill = useMyCol('paired',5),
           textSize = 15)
```

![](https://files.mdnice.com/user/15573/9808647c-5cd1-4cc5-90c4-dea9ddbcaef0.png)

**Change legend position**:

```R
# change pos
annoLegend(object = p,
           relPos = c(0.2,0.9),
           labels = paste('legend ',1:5),
           pch = 21,
           col = 'black',
           fill = useMyCol('paired',5),
           textSize = 15)
```

![](https://files.mdnice.com/user/15573/59869b54-93dd-41f5-8e4f-841ae4a09029.png)

Add **multiple shapes**:

```R
# multiple shapes
annoLegend(object = p,
           relPos = c(0.2,0.9),
           labels = paste('legend ',1:5),
           pch = 21:25,
           col = 'black',
           fill = useMyCol('paired',5),
           textSize = 15)
```

![](https://files.mdnice.com/user/15573/d2a5dd1f-055f-4826-b274-b259382566e5.png)

Define **x and y position**:

```R
# define x and y position
annoLegend(object = p,
           xPosition = 12,
           yPosition = 5,
           labels = paste('legend ',1:5),
           pch = 21:25,
           col = 'black',
           fill = useMyCol('paired',5),
           textSize = 15)
```

![](https://files.mdnice.com/user/15573/df731b57-d99c-4ff8-8aa0-f7499dd79cba.png)

## Example

Let's see an example:

```R
data("pdot")

pdot
```

![](https://files.mdnice.com/user/15573/08000da8-7c86-46f8-8c2b-d2dc3c211322.png)

We add some annotations on this figure:

```R
# add segment
P1 <- annoSegment(object = pdot,
                  annoPos = 'top',
                  xPosition = c(1:21),
                  yPosition = 8.8,
                  segWidth = 0.7,
                  pCol = c(useMyCol('stallion',20),'orange'))

# add rect1
P2 <- annoRect(object = P1,
               annoPos = 'left',
               annoManual = T,
               yPosition = list(c(0.5,4.5),
                                c(4.5,8.5)),
               xPosition = c(-3.5,0.3),
               pCol = rep('white',2),
               pFill = useMyCol('calm',2),
               alpha = 0.5)

# add rect2
P3 <- annoRect(object = P2,
               annoPos = 'left',
               annoManual = T,
               yPosition = list(c(2.5),
                                c(6.5)),
               xPosition = c(-3.5,16.5),
               pCol = 'black',
               pFill = 'transparent',
               lty = 'dashed',
               lwd = 3)

# add branch
P4 <- annoSegment(object = P3,
                  annoPos = 'top',
                  annoManual = T,
                  xPosition = list(c(1,3,4,7,9,11,12,15,17,19,20),
                                   c(2,3,6,8,10,11,14,16,18,19,21)),
                  yPosition = 9.2,
                  segWidth = 0.8,
                  pCol = rep('black',11),
                  addBranch = T,
                  branDirection = -1,
                  lwd = 3)

# add text
text <- c('Mesothelial','Extragonadal','Gonadal','Supporting lineage','Interstitial lineage',
          'Testis fate','Early supporting','Granulosa','Sertoli','sPAX8','Mesenchymal')

# add text
annoSegment(object = P4,
            annoPos = 'top',
            annoManual = T,
            xPosition = list(c(1,3,4,7,9,11,12,15,17,19,20),
                             c(2,3,6,8,10,11,14,16,18,19,21)),
            yPosition = 9.2,
            segWidth = 0.8,
            pCol = rep('black',11),
            addBranch = T,
            branDirection = -1,
            lwd = 3,
            addText = T,
            textLabel = text,
            textCol = c(rep('black',5),'blue',rep('black',5)),
            textRot = 45,
            hjust = 0)
```

![](https://files.mdnice.com/user/15573/2353346c-d9ee-43af-9425-c6e86bdf7dca.png)

## End

More paremeters see:

```R
?useMyCol
?annoPoint
?annoRect
?annoSegment
?annoImage
?annoLegend
```
