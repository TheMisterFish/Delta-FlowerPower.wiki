On this page you'll read about how the different waypoints are calculated in the field application.

Inside the field_application actions folder you'll find the [``CalculateActions.js``](https://git.fhict.nl/I382949/flowerpower/-/blob/master/field_application/src/actions/CalculateActions.js) file.

This action file is used to perform the different calculations to gather the correct gps coordinates of a location.

<hr>

At the start of the script, the different points used in the calculations are gathered:
```javascript
    calculateGpsCords(my_pos_1, my_pos_2, my_pos_3, my_pos_4, image_size_width, image_size_height) {
        const start_pos = my_pos_1;
        const pos_1 = [my_pos_2[0], my_pos_2[1]];
        const pos_2 = [my_pos_4[0], my_pos_4[1]];
        const pos_3 = [my_pos_3[0], my_pos_3[1]];
```

After this the longest side is calculated. This is used to calculate what the width side and the height side of the selected location is. This is also important to know which way the drone will look when making a image.

This is done using the ``bearing`` function inside this file. This will return the direction is between towo gps points.

```javascript
        // Get longest side
        const length_1 = CalculateActions.distanceInMBetweenEarthCoordinates(
            start_pos[0],
            start_pos[1],
            pos_1[0],
            pos_1[1]
        );
        const length_2 = CalculateActions.distanceInMBetweenEarthCoordinates(
            start_pos[0],
            start_pos[1],
            pos_2[0],
            pos_2[1]
        );

        var width, height;
        var images_taken_width, images_taken_height;
        var heading_width, heading_height;

        if (length_1 > length_2) {
            //van links naar rechts
            images_taken_width = Math.ceil(length_1 / image_size_width);
            images_taken_height = Math.ceil(length_2 / image_size_height);
            width = length_1;
            height = length_2;
            heading_width = CalculateActions.bearing(
                start_pos[0],
                start_pos[1],
                pos_1[0],
                pos_1[1]
            );
            heading_height = CalculateActions.bearing(
                start_pos[0],
                start_pos[1],
                pos_2[0],
                pos_2[1]
            );
        } else {
            // van boven naar onder
            images_taken_width = Math.ceil(length_2 / image_size_width);
            images_taken_height = Math.ceil(length_1 / image_size_height);
            width = length_2;
            height = length_1;
            heading_width = CalculateActions.bearing(
                start_pos[0],
                start_pos[1],
                pos_2[0],
                pos_2[1]
            );
            heading_height = CalculateActions.bearing(
                start_pos[0],
                start_pos[1],
                pos_1[0],
                pos_1[1]
            );
        }
```

After the correct sides are calculated and also the heading of the drone is calculated, it's time to get the start position for the first image. This is done using the destVincenty function. 

First the offset is calculated by calculating the center point of an image. Then the start position is calculated by setting the start gps position, and adding the width and height offset with the correct heading:

```javascript
        // Get total images we will take
        const total_images = Math.ceil(
            images_taken_width * images_taken_height
        );
        // Get offsets in meters
        const width_offset =
            (images_taken_width * image_size_width - width) / 2;
        const height_offset =
            (images_taken_height * image_size_height - height) / 2;

        // Get real startpos (with image offset)
        var real_start_pos = CalculateActions.destVincenty(
            start_pos[0],
            start_pos[1],
            heading_width,
            width_offset * -1
        );
        
        real_start_pos = CalculateActions.destVincenty(
            real_start_pos[0],
            real_start_pos[1],
            heading_height,
            height_offset * -1
        );
```

After we know the absolute start position, we can loop trough all the waypoints we have to add. This is done by looping trough the total images we have to take in the height, and loop through the total images we have to take in the width. Each point is calculated with the same ``destVincenty`` function:

```javascript
        var gps_cords = [];
        var point;

        for (let i = 0; i < images_taken_height; i++) {
            const height_offset =
                i * image_size_height + image_size_height / 2;
            point = CalculateActions.destVincenty(
                real_start_pos[0],
                real_start_pos[1],
                heading_height,
                height_offset
            );
            for (let i = 0; i < images_taken_width; i++) {
                const width_offset =
                    i * image_size_width + image_size_width / 2;
                let new_point = CalculateActions.destVincenty(
                    point[0],
                    point[1],
                    heading_width,
                    width_offset
                );
                gps_cords.push(new_point);
            }
        }
```

Each new GPS point is stored in an array. After all points are calculated, the function returns the points, total images taken in the width, total images taken in the height and the heading of the drone:

```javascript
        return {
            points: gps_cords,
            width: images_taken_width,
            height: images_taken_height,
            heading: heading_height
        }
    },
```