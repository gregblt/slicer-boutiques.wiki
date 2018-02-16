## Boutiques descriptor

This tool has been described by a [Boutiques](https://github.com/boutiques/boutiques) descriptor with the following inputs:

| Name                 | Id              | Type   | Optional | Details                                                                                                     
|
|----------------------|-----------------|--------|----------|-------------------------------------------------------------------------------------------------------------|
| Input                | input           | Path   | No       | Input image to resample                                                                                     |
| Centered transform   | centered_flag   | Flag   | No       | Set the center of the transformation to the center of the input image                                       |
| Transformation       | transform       | Path   | No       | Path to the transformation file                                                                             |
| Interpolation method | interpolation   | String | No       | Interpolation method to use ("linear", "nn" (nearest neighborhoor), "ws" (WindowedSinc)or "bs" (BSpline) ). |
| Output filename      | output_filename | Path   | No       | Filename for the output                                                                                     |
| Log filename         | log_file_name   | Path   | No       | Log filename                                                                                                |

