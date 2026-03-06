
<!-- rnb-text-begin -->

---
title: "CAT 1"
author: "152894"
date: "2025-06-19" 
output: 
  pdf_document: 
    toc: true
    toc_depth: 4
    number_sections: true
    fig_height: 6
    fig_crop: false
    keep_tex: true
    latex_engine: xelatex
  html_notebook: 
    toc: true 
    toc_depth: 4 
    number_sections: true 
    fig_width: 6 
    self_contained: false 
  word_document: 
    toc: true 
    toc_depth: 4 
    number_sections: true 
    fig_width: 6 
    keep_md: true 
  html_document: 
    toc: true
    toc_depth: 4
    number_sections: true
    fig_width: 6
    fig_height: 6
    self_contained: false
    keep_md: true
---


<!-- rnb-text-end -->


<!-- rnb-chunk-begin -->


<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1zb3VyY2UtYmVnaW4gZXlKa1lYUmhJam9pWUdCZ2NseHVhV1lnS0NGY0luQmhZMjFoYmx3aUlDVnBiaVVnYVc1emRHRnNiR1ZrTG5CaFkydGhaMlZ6S0NsYkxDQmNJbEJoWTJ0aFoyVmNJbDBwSUhzZ1hHNXBibk4wWVd4c0xuQmhZMnRoWjJWektGd2ljR0ZqYldGdVhDSXNJR1JsY0dWdVpHVnVZMmxsY3lBOUlGUlNWVVVwSUZ4dWJHbGljbUZ5ZVNoY0luQmhZMjFoYmx3aUxDQmphR0Z5WVdOMFpYSXViMjVzZVNBOUlGUlNWVVVwSUZ4dWZTQmNibkJoWTIxaGJqbzZjRjlzYjJGa0tGd2lhR1Z5WlZ3aUtTQmNibXR1YVhSeU9qcHZjSFJ6WDJ0dWFYUWtjMlYwS0hKdmIzUXVaR2x5SUQwZ2FHVnlaVG82YUdWeVpTZ3BLU0JjYm1CZ1lDSjkgLS0+XG5cbmBgYHJcbmlmICghXCJwYWNtYW5cIiAlaW4lIGluc3RhbGxlZC5wYWNrYWdlcygpWywgXCJQYWNrYWdlXCJdKSB7IFxuaW5zdGFsbC5wYWNrYWdlcyhcInBhY21hblwiLCBkZXBlbmRlbmNpZXMgPSBUUlVFKSBcbmxpYnJhcnkoXCJwYWNtYW5cIiwgY2hhcmFjdGVyLm9ubHkgPSBUUlVFKSBcbn0gXG5wYWNtYW46OnBfbG9hZChcImhlcmVcIikgXG5rbml0cjo6b3B0c19rbml0JHNldChyb290LmRpciA9IGhlcmU6OmhlcmUoKSkgXG5gYGBcblxuPCEtLSBybmItc291cmNlLWVuZCAtLT5cbiJ9 -->


<!-- rnb-source-begin eyJkYXRhIjoiYGBgclxuaWYgKCFcInBhY21hblwiICVpbiUgaW5zdGFsbGVkLnBhY2thZ2VzKClbLCBcIlBhY2thZ2VcIl0pIHsgXG5pbnN0YWxsLnBhY2thZ2VzKFwicGFjbWFuXCIsIGRlcGVuZGVuY2llcyA9IFRSVUUpIFxubGlicmFyeShcInBhY21hblwiLCBjaGFyYWN0ZXIub25seSA9IFRSVUUpIFxufSBcbnBhY21hbjo6cF9sb2FkKFwiaGVyZVwiKSBcbmtuaXRyOjpvcHRzX2tuaXQkc2V0KHJvb3QuZGlyID0gaGVyZTo6aGVyZSgpKSBcbmBgYCJ9 -->

```r
if (!"pacman" %in% installed.packages()[, "Package"]) { 
install.packages("pacman", dependencies = TRUE) 
library("pacman", character.only = TRUE) 
} 
pacman::p_load("here") 
knitr::opts_knit$set(root.dir = here::here()) 
```

<!-- rnb-source-end -->


<!-- rnb-output-end -->

<!-- rnb-chunk-end -->


<!-- rnb-text-begin -->


# Load Data Set


<!-- rnb-text-end -->


<!-- rnb-chunk-begin -->


<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1zb3VyY2UtYmVnaW4gZXlKa1lYUmhJam9pWUdCZ2NseHVjR0ZqYldGdU9qcHdYMnh2WVdRb1hDSnlaV0ZrY2x3aUtTQmNibUp5WVc1amFGOXZjbVJsY25NZ1BDMGdjbVZoWkY5amMzWW9YQ0l1TDJSaGRHRXZZbkpoYm1Ob1gyOXlaR1Z5WDJSaGRHRXVZM04yWENJc1hHNGdJQ0FnSUNBZ0lDQWdJQ0FnSUNBZ0lDQWdJQ0FnSUNBZ0lDQWdZMjlzWDNSNWNHVnpJRDBnWTI5c2N5aGNiaUFnSUNCTmIyNTBhQ0E5SUdOdmJGOWtZWFJsS0dadmNtMWhkQ0E5SUZ3aUpWa3RKVzFjSWlrc1hHNGdJQ0FnUW5KaGJtTm9RMjkxYm5SNUlEMGdZMjlzWDJaaFkzUnZjaWhzWlhabGJITWdQU0JqS0Z3aVMybHpkVzExWENJc0lGd2lUVzl0WW1GellWd2lMQ0JjSWs1aGFYSnZZbWxjSWl3Z1hDSk9ZV3QxY25WY0lpd2dYQ0pPZVdWeWFWd2lMQ0JjSWxWaGMybHVJRWRwYzJoMVhDSXBLU3hjYmlBZ0lDQlViM1JoYkZKbGRtVnVkV1VnUFNCamIyeGZaRzkxWW14bEtDa3NYRzRnSUNBZ1RuVnRZbVZ5VDJaUGNtUmxjbk1nUFNCamIyeGZhVzUwWldkbGNpZ3BMRnh1SUNBZ0lFRjJaMDl5WkdWeVZtRnNkV1VnUFNCamIyeGZaRzkxWW14bEtDbGNiaUFnS1Z4dUtWeHVhR1ZoWkNoaWNtRnVZMmhmYjNKa1pYSnpLVnh1WUdCZ0luMD0gLS0+XG5cbmBgYHJcbnBhY21hbjo6cF9sb2FkKFwicmVhZHJcIikgXG5icmFuY2hfb3JkZXJzIDwtIHJlYWRfY3N2KFwiLi9kYXRhL2JyYW5jaF9vcmRlcl9kYXRhLmNzdlwiLFxuICAgICAgICAgICAgICAgICAgICAgICAgICAgIGNvbF90eXBlcyA9IGNvbHMoXG4gICAgTW9udGggPSBjb2xfZGF0ZShmb3JtYXQgPSBcIiVZLSVtXCIpLFxuICAgIEJyYW5jaENvdW50eSA9IGNvbF9mYWN0b3IobGV2ZWxzID0gYyhcIktpc3VtdVwiLCBcIk1vbWJhc2FcIiwgXCJOYWlyb2JpXCIsIFwiTmFrdXJ1XCIsIFwiTnllcmlcIiwgXCJVYXNpbiBHaXNodVwiKSksXG4gICAgVG90YWxSZXZlbnVlID0gY29sX2RvdWJsZSgpLFxuICAgIE51bWJlck9mT3JkZXJzID0gY29sX2ludGVnZXIoKSxcbiAgICBBdmdPcmRlclZhbHVlID0gY29sX2RvdWJsZSgpXG4gIClcbilcbmhlYWQoYnJhbmNoX29yZGVycylcbmBgYFxuXG48IS0tIHJuYi1zb3VyY2UtZW5kIC0tPlxuIn0= -->


<!-- rnb-source-begin eyJkYXRhIjoiYGBgclxucGFjbWFuOjpwX2xvYWQoXCJyZWFkclwiKSBcbmJyYW5jaF9vcmRlcnMgPC0gcmVhZF9jc3YoXCIuL2RhdGEvYnJhbmNoX29yZGVyX2RhdGEuY3N2XCIsXG4gICAgICAgICAgICAgICAgICAgICAgICAgICAgY29sX3R5cGVzID0gY29scyhcbiAgICBNb250aCA9IGNvbF9kYXRlKGZvcm1hdCA9IFwiJVktJW1cIiksXG4gICAgQnJhbmNoQ291bnR5ID0gY29sX2ZhY3RvcihsZXZlbHMgPSBjKFwiS2lzdW11XCIsIFwiTW9tYmFzYVwiLCBcIk5haXJvYmlcIiwgXCJOYWt1cnVcIiwgXCJOeWVyaVwiLCBcIlVhc2luIEdpc2h1XCIpKSxcbiAgICBUb3RhbFJldmVudWUgPSBjb2xfZG91YmxlKCksXG4gICAgTnVtYmVyT2ZPcmRlcnMgPSBjb2xfaW50ZWdlcigpLFxuICAgIEF2Z09yZGVyVmFsdWUgPSBjb2xfZG91YmxlKClcbiAgKVxuKVxuaGVhZChicmFuY2hfb3JkZXJzKVxuYGBgIn0= -->

```r
pacman::p_load("readr") 
branch_orders <- read_csv("./data/branch_order_data.csv",
                            col_types = cols(
    Month = col_date(format = "%Y-%m"),
    BranchCounty = col_factor(levels = c("Kisumu", "Mombasa", "Nairobi", "Nakuru", "Nyeri", "Uasin Gishu")),
    TotalRevenue = col_double(),
    NumberOfOrders = col_integer(),
    AvgOrderValue = col_double()
  )
)
head(branch_orders)
```

<!-- rnb-source-end -->


<!-- rnb-output-end -->

<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1mcmFtZS1iZWdpbiBleUp0WlhSaFpHRjBZU0k2ZXlKamJHRnpjMlZ6SWpwYkluUmliRjlrWmlJc0luUmliQ0lzSW1SaGRHRXVabkpoYldVaVhTd2libkp2ZHlJNk5pd2libU52YkNJNk5Td2ljM1Z0YldGeWVTSTZleUpCSUhScFltSnNaU0k2V3lJMklNT1hJRFVpWFgxOUxDSnlaR1lpT2lKSU5ITkpRVUZCUVVGQlFVRkNiakZUZDFjMFZFMVNSREZpYm1Nek1uQlNWVk5RVVVRclFVVnBiMVkxTmxGVGVUQnZiMlpUVmt0d1lXeEJkRVo2YzFwS1JFWTFOMkVyT0cxR1ExRkZXakkxU1daQlJHbDRTVlppY2pSb2RubEpWWHAyT0Vkb1dWSjROM0Z0VVd4UFMzaHVOVzV1T0ZwMVluUnVUM296WkRseU9VNXBSbXRuTUZGNGJsQkJVa1Z3SzJSUWNtMHpVekJuVlZGb1ExRnBTMVJYZG05aWNrOHZXVmMzUW1KWlNrcDJablE1YTJ0dEt5OHJaRkJpYUdZeU1rUk5UVFJHVGxGaFl6SjVkR2QwUlRoeVFuWlpZV2x1VW5OclYxWnlOMmQxT0dwV2QxUmhNbE5LV1VaTmJXdERNVUk1U2tOaWRYRm9PVEZFY0ZONFdVRmhhVzFIVUdOeE1FZElTRTQzT1VaWGRFMVVablZZVkV0T1ZqVjBiakZJUWpVNU5FTmlVMlV6Y1dodmRFY3pPRzFKTlhCWVUzSnVVR2sxUTI0MlZIQTFVRXczTHl0aGFpczBlVTF5TlRjMFVIWXlNaXQ2VEhobVltSTRSRXd6ZGpGM1ZtdzJWazVuUmxOalpVeFJWR0pwWTJWT1VFaDNVVE4yWXpnNVlucE5WRWgyWXpobVltNXFOU3RpWm1rMll6VldTbW96ZGs5bVMzVjVlVFZ3ZDFaRGIwZE5SV3BLWVhWS1JESTBPVEZzVkcxcmVqRldlU3R2VTNOV1RsWlZXRVZEU1hOMVlXVlhlWEpXZUdORWNHODVTSGd6Y2tsMFVFWnZOVGxHTUhaQlUyVlZVVWR3TmpoV1ZISlhXbVJpVFVKUFJ6YzJTRmszUmxrdlVHMUljblV3YUhKWGFETndUMGRLTUROaFRuSnhXRXRwYVhOS1drdElaSHBNVkhoUFRrRk9TVUpYUzBSc09WbFRhM1owVWxFeFYyWk9USGRXZURsMmJFaE1ZM1ZQTlRSUU1XNTRMMWRhUjA5RmJVdEhPRXhyYlVWMlZVeG9XakIzUVZGMVVHTnpia05yWTBOaVVYZGtXVEUxY2xKeVdHdFZUbW96VFVkU1ZGWkNLMnRZUTNKYVRGUlhXRVpsYjBaeFQyeFhPVzFqYUd0cGRVSnBUblpQTmpjNWVHcHBTVW81WjAxQlFVRTlQU0o5IC0tPlxuXG48ZGl2IGRhdGEtcGFnZWR0YWJsZT1cImZhbHNlXCI+XG4gIDxzY3JpcHQgZGF0YS1wYWdlZHRhYmxlLXNvdXJjZSB0eXBlPVwiYXBwbGljYXRpb24vanNvblwiPlxue1wiY29sdW1uc1wiOlt7XCJsYWJlbFwiOltcIk1vbnRoXCJdLFwibmFtZVwiOlsxXSxcInR5cGVcIjpbXCJkYXRlXCJdLFwiYWxpZ25cIjpbXCJyaWdodFwiXX0se1wibGFiZWxcIjpbXCJCcmFuY2hDb3VudHlcIl0sXCJuYW1lXCI6WzJdLFwidHlwZVwiOltcImZjdHJcIl0sXCJhbGlnblwiOltcImxlZnRcIl19LHtcImxhYmVsXCI6W1wiVG90YWxSZXZlbnVlXCJdLFwibmFtZVwiOlszXSxcInR5cGVcIjpbXCJkYmxcIl0sXCJhbGlnblwiOltcInJpZ2h0XCJdfSx7XCJsYWJlbFwiOltcIk51bWJlck9mT3JkZXJzXCJdLFwibmFtZVwiOls0XSxcInR5cGVcIjpbXCJpbnRcIl0sXCJhbGlnblwiOltcInJpZ2h0XCJdfSx7XCJsYWJlbFwiOltcIkF2Z09yZGVyVmFsdWVcIl0sXCJuYW1lXCI6WzVdLFwidHlwZVwiOltcImRibFwiXSxcImFsaWduXCI6W1wicmlnaHRcIl19XSxcImRhdGFcIjpbe1wiMVwiOlwiMjAyMS0wMS0wMVwiLFwiMlwiOlwiTmFpcm9iaVwiLFwiM1wiOlwiMjM0Ljc1XCIsXCI0XCI6XCIyXCIsXCI1XCI6XCIxMTcuMzc1MFwifSx7XCIxXCI6XCIyMDIxLTAyLTAxXCIsXCIyXCI6XCJOYWlyb2JpXCIsXCIzXCI6XCIxMTc4LjY2XCIsXCI0XCI6XCI1XCIsXCI1XCI6XCIyMzUuNzMyMFwifSx7XCIxXCI6XCIyMDIxLTAzLTAxXCIsXCIyXCI6XCJLaXN1bXVcIixcIjNcIjpcIjI2OS4xOFwiLFwiNFwiOlwiMVwiLFwiNVwiOlwiMjY5LjE4MDBcIn0se1wiMVwiOlwiMjAyMS0wMy0wMVwiLFwiMlwiOlwiTmFpcm9iaVwiLFwiM1wiOlwiMjIzMi41NFwiLFwiNFwiOlwiMTFcIixcIjVcIjpcIjIwMi45NTgyXCJ9LHtcIjFcIjpcIjIwMjEtMDMtMDFcIixcIjJcIjpcIk5ha3VydVwiLFwiM1wiOlwiNDkxLjg4XCIsXCI0XCI6XCIyXCIsXCI1XCI6XCIyNDUuOTQwMFwifSx7XCIxXCI6XCIyMDIxLTAzLTAxXCIsXCIyXCI6XCJOeWVyaVwiLFwiM1wiOlwiMjQ1LjY3XCIsXCI0XCI6XCIxXCIsXCI1XCI6XCIxMjIuODM1MFwifV0sXCJvcHRpb25zXCI6e1wiY29sdW1uc1wiOntcIm1pblwiOnt9LFwibWF4XCI6WzEwXSxcInRvdGFsXCI6WzVdfSxcInJvd3NcIjp7XCJtaW5cIjpbMTBdLFwibWF4XCI6WzEwXSxcInRvdGFsXCI6WzZdfSxcInBhZ2VzXCI6e319fVxuICA8XC9zY3JpcHQ+XG48XC9kaXY+XG5cbjwhLS0gcm5iLWZyYW1lLWVuZCAtLT5cbiJ9 -->


<!-- rnb-frame-begin eyJtZXRhZGF0YSI6eyJjbGFzc2VzIjpbInRibF9kZiIsInRibCIsImRhdGEuZnJhbWUiXSwibnJvdyI6NiwibmNvbCI6NSwic3VtbWFyeSI6eyJBIHRpYmJsZSI6WyI2IMOXIDUiXX19LCJyZGYiOiJINHNJQUFBQUFBQUFCbjFTd1c0VE1SRDFibmMzMnBSVVNQUUQrQUVpb1Y1NlFTeTBvb2ZTVktwYWxBdEZ6c1pKREY1N2ErOG1GQ1FFWjI1SWZBRGl4SVZicjRodnlJVXp2OEdoWVJ4N3FtUWxPS3huNW5uOFp1YnRuT3ozZDlyOU5pRmtnMFF4blBBUkVwK2RQcm0zUzBnVVFoQ1FpS1RXdm9ick8vWVc3QmJZSkp2ZnQ5a2ttKy8rZFBiaGYyMkRNTTRGTlFhYzJ5dGd0RThyQnZZYWluUnNrV1ZyN2d1OGpWd1RhMlNKWUZNbWtDMUI5SkNidXFoOTFEcFN4WUFhaW1HUGNxMEdISE43OUZXdE1UZnVYVEtOVjV0bjFIQjU5NENiU2UzcWhvdEczOG1JNXBYU3JuUGk1Q242VHA1UEw3Lythais0eU1yNTc0UHYyMit6THhmYmI4REwzdjF3Vmw2Vk5nRlNjZUxRVGJpY2VOUEh3UTN2Yzg5YnpNVEh2YzhmYm5qNStiZmk2YzVWSmozdk9mS3V5eTVwd1ZDb0dNRWpKYXVKRDI0OTFsVG1rejFWeStvU3NWTlZVWEVDSXN1YWVXeXJWeGNEcG85SHgzckl0UEZvNTlGMHZBU2VVUUdwNjhWVHJXWmRiTUJPRzc2SFk3RlkvUG1IcnUwaHJXaDNwT0dKMDNhTnJxWEtpaXNKWktIZHpMVHhPTkFOSUJXS0RsOVlTa3Z0UlExV2ZOTHdWeDl2bEhMY3VPNTRQMW54L1daR09FbUtHOExrbUV2VUxoWjB3QVF1UGNzbkNrY0NiUXdkWTE1clJyWGtVTmozTUdSVFZCK2tYQ3JaTFRXWEZlb0ZxT2xXOW1jaGtpdUJpTnZPNjc5eGppSUo5Z01BQUE9PSJ9 -->

<div data-pagedtable="false">
  <script data-pagedtable-source type="application/json">
{"columns":[{"label":["Month"],"name":[1],"type":["date"],"align":["right"]},{"label":["BranchCounty"],"name":[2],"type":["fctr"],"align":["left"]},{"label":["TotalRevenue"],"name":[3],"type":["dbl"],"align":["right"]},{"label":["NumberOfOrders"],"name":[4],"type":["int"],"align":["right"]},{"label":["AvgOrderValue"],"name":[5],"type":["dbl"],"align":["right"]}],"data":[{"1":"2021-01-01","2":"Nairobi","3":"234.75","4":"2","5":"117.3750"},{"1":"2021-02-01","2":"Nairobi","3":"1178.66","4":"5","5":"235.7320"},{"1":"2021-03-01","2":"Kisumu","3":"269.18","4":"1","5":"269.1800"},{"1":"2021-03-01","2":"Nairobi","3":"2232.54","4":"11","5":"202.9582"},{"1":"2021-03-01","2":"Nakuru","3":"491.88","4":"2","5":"245.9400"},{"1":"2021-03-01","2":"Nyeri","3":"245.67","4":"1","5":"122.8350"}],"options":{"columns":{"min":{},"max":[10],"total":[5]},"rows":{"min":[10],"max":[10],"total":[6]},"pages":{}}}
  </script>
</div>

<!-- rnb-frame-end -->


<!-- rnb-output-end -->

<!-- rnb-chunk-end -->


<!-- rnb-text-begin -->


# Initial Exploratory Data Analysis

## Measures of Frequency

**Dimensions**


<!-- rnb-text-end -->


<!-- rnb-chunk-begin -->


<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1zb3VyY2UtYmVnaW4gZXlKa1lYUmhJam9pWUdCZ2NseHVaR2x0S0dKeVlXNWphRjl2Y21SbGNuTXBYRzVnWUdBaWZRPT0gLS0+XG5cbmBgYHJcbmRpbShicmFuY2hfb3JkZXJzKVxuYGBgXG5cbjwhLS0gcm5iLXNvdXJjZS1lbmQgLS0+XG4ifQ== -->


<!-- rnb-source-begin eyJkYXRhIjoiYGBgclxuZGltKGJyYW5jaF9vcmRlcnMpXG5gYGAifQ== -->

```r
dim(branch_orders)
```

<!-- rnb-source-end -->


<!-- rnb-output-end -->

<!-- rnb-output-begin eyJkYXRhIjoiWzFdIDI5MyAgIDVcbiJ9 -->

```
[1] 293   5
```



<!-- rnb-output-end -->

<!-- rnb-chunk-end -->


<!-- rnb-text-begin -->


**Data Types**


<!-- rnb-text-end -->


<!-- rnb-chunk-begin -->


<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1zb3VyY2UtYmVnaW4gZXlKa1lYUmhJam9pWUdCZ2NseHVjMkZ3Y0d4NUtHSnlZVzVqYUY5dmNtUmxjbk1zSUdOc1lYTnpLVnh1WUdCZ0luMD0gLS0+XG5cbmBgYHJcbnNhcHBseShicmFuY2hfb3JkZXJzLCBjbGFzcylcbmBgYFxuXG48IS0tIHJuYi1zb3VyY2UtZW5kIC0tPlxuIn0= -->


<!-- rnb-source-begin eyJkYXRhIjoiYGBgclxuc2FwcGx5KGJyYW5jaF9vcmRlcnMsIGNsYXNzKVxuYGBgIn0= -->

```r
sapply(branch_orders, class)
```

<!-- rnb-source-end -->


<!-- rnb-output-end -->

<!-- rnb-output-begin eyJkYXRhIjoiICAgICAgICAgTW9udGggICBCcmFuY2hDb3VudHkgICBUb3RhbFJldmVudWUgTnVtYmVyT2ZPcmRlcnMgIEF2Z09yZGVyVmFsdWUgXG4gICAgICAgIFwiRGF0ZVwiICAgICAgIFwiZmFjdG9yXCIgICAgICBcIm51bWVyaWNcIiAgICAgIFwiaW50ZWdlclwiICAgICAgXCJudW1lcmljXCIgXG4ifQ== -->

```
         Month   BranchCounty   TotalRevenue NumberOfOrders  AvgOrderValue 
        "Date"       "factor"      "numeric"      "integer"      "numeric" 
```



<!-- rnb-output-end -->

<!-- rnb-chunk-end -->


<!-- rnb-text-begin -->


## Measures of Central Tendency


<!-- rnb-text-end -->


<!-- rnb-chunk-begin -->


<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1zb3VyY2UtYmVnaW4gZXlKa1lYUmhJam9pWUdCZ2NseHVjM1Z0YldGeWVTaGljbUZ1WTJoZmIzSmtaWEp6S1Z4dVlHQmdJbjA9IC0tPlxuXG5gYGByXG5zdW1tYXJ5KGJyYW5jaF9vcmRlcnMpXG5gYGBcblxuPCEtLSBybmItc291cmNlLWVuZCAtLT5cbiJ9 -->


<!-- rnb-source-begin eyJkYXRhIjoiYGBgclxuc3VtbWFyeShicmFuY2hfb3JkZXJzKVxuYGBgIn0= -->

```r
summary(branch_orders)
```

<!-- rnb-source-end -->


<!-- rnb-output-end -->

<!-- rnb-output-begin eyJkYXRhIjoiICAgICBNb250aCAgICAgICAgICAgICAgICAgQnJhbmNoQ291bnR5ICBUb3RhbFJldmVudWUgICAgICAgTnVtYmVyT2ZPcmRlcnMgICBBdmdPcmRlclZhbHVlICAgIFxuIE1pbi4gICA6MjAyMS0wMS0wMSAgIEtpc3VtdSAgICAgOjQ2ICAgIE1pbi4gICA6ICAgIDE2Ljg0ICAgTWluLiAgIDogIDEuMDAgICBNaW4uICAgOiAgMTYuODQgIFxuIDFzdCBRdS46MjAyMi0wNS0wMSAgIE1vbWJhc2EgICAgOjQ4ICAgIDFzdCBRdS46ICAxMDM5LjU3ICAgMXN0IFF1LjogIDQuMDAgICAxc3QgUXUuOiAyNDUuOTQgIFxuIE1lZGlhbiA6MjAyMy0wNS0wMSAgIE5haXJvYmkgICAgOjUzICAgIE1lZGlhbiA6ICAyOTUwLjQwICAgTWVkaWFuIDogIDguMDAgICBNZWRpYW4gOiAzMTcuNjAgIFxuIE1lYW4gICA6MjAyMy0wNC0yOCAgIE5ha3VydSAgICAgOjQ4ICAgIE1lYW4gICA6ICA5OTgyLjczICAgTWVhbiAgIDogMjcuOTMgICBNZWFuICAgOiAzNDkuNDYgIFxuIDNyZCBRdS46MjAyNC0wNS0wMSAgIE55ZXJpICAgICAgOjQ5ICAgIDNyZCBRdS46ICA2Nzk1LjMwICAgM3JkIFF1LjogMTcuMDAgICAzcmQgUXUuOiA0MDcuODQgIFxuIE1heC4gICA6MjAyNS0wNS0wMSAgIFVhc2luIEdpc2h1OjQ5ICAgIE1heC4gICA6MTkxODc3LjcwICAgTWF4LiAgIDo0MjQuMDAgICBNYXguICAgOjMxNzYuNzIgIFxuIn0= -->

```
     Month                 BranchCounty  TotalRevenue       NumberOfOrders   AvgOrderValue    
 Min.   :2021-01-01   Kisumu     :46    Min.   :    16.84   Min.   :  1.00   Min.   :  16.84  
 1st Qu.:2022-05-01   Mombasa    :48    1st Qu.:  1039.57   1st Qu.:  4.00   1st Qu.: 245.94  
 Median :2023-05-01   Nairobi    :53    Median :  2950.40   Median :  8.00   Median : 317.60  
 Mean   :2023-04-28   Nakuru     :48    Mean   :  9982.73   Mean   : 27.93   Mean   : 349.46  
 3rd Qu.:2024-05-01   Nyeri      :49    3rd Qu.:  6795.30   3rd Qu.: 17.00   3rd Qu.: 407.84  
 Max.   :2025-05-01   Uasin Gishu:49    Max.   :191877.70   Max.   :424.00   Max.   :3176.72  
```



<!-- rnb-output-end -->

<!-- rnb-chunk-end -->


<!-- rnb-text-begin -->


## Measures of Distribution

**Separating Numeric Data**


<!-- rnb-text-end -->


<!-- rnb-chunk-begin -->


<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1zb3VyY2UtYmVnaW4gZXlKa1lYUmhJam9pWUdCZ2NseHViblZ0WlhKcFkxOWljbUZ1WTJoZmIzSmtaWEp6SUR3dElHSnlZVzVqYUY5dmNtUmxjbk5iTEdNb1hDSlViM1JoYkZKbGRtVnVkV1ZjSWl3Z1hDSk9kVzFpWlhKUFprOXlaR1Z5YzF3aUxDQmNJa0YyWjA5eVpHVnlWbUZzZFdWY0lpbGRYRzVnWUdBaWZRPT0gLS0+XG5cbmBgYHJcbm51bWVyaWNfYnJhbmNoX29yZGVycyA8LSBicmFuY2hfb3JkZXJzWyxjKFwiVG90YWxSZXZlbnVlXCIsIFwiTnVtYmVyT2ZPcmRlcnNcIiwgXCJBdmdPcmRlclZhbHVlXCIpXVxuYGBgXG5cbjwhLS0gcm5iLXNvdXJjZS1lbmQgLS0+XG4ifQ== -->


<!-- rnb-source-begin eyJkYXRhIjoiYGBgclxubnVtZXJpY19icmFuY2hfb3JkZXJzIDwtIGJyYW5jaF9vcmRlcnNbLGMoXCJUb3RhbFJldmVudWVcIiwgXCJOdW1iZXJPZk9yZGVyc1wiLCBcIkF2Z09yZGVyVmFsdWVcIildXG5gYGAifQ== -->

```r
numeric_branch_orders <- branch_orders[,c("TotalRevenue", "NumberOfOrders", "AvgOrderValue")]
```

<!-- rnb-source-end -->


<!-- rnb-output-end -->

<!-- rnb-chunk-end -->


<!-- rnb-text-begin -->


### Standard Deviation


<!-- rnb-text-end -->


<!-- rnb-chunk-begin -->


<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1zb3VyY2UtYmVnaW4gZXlKa1lYUmhJam9pWUdCZ2NseHVjMkZ3Y0d4NUtHNTFiV1Z5YVdOZlluSmhibU5vWDI5eVpHVnljMXNzWFN3Z2MyUXBYRzVnWUdBaWZRPT0gLS0+XG5cbmBgYHJcbnNhcHBseShudW1lcmljX2JyYW5jaF9vcmRlcnNbLF0sIHNkKVxuYGBgXG5cbjwhLS0gcm5iLXNvdXJjZS1lbmQgLS0+XG4ifQ== -->


<!-- rnb-source-begin eyJkYXRhIjoiYGBgclxuc2FwcGx5KG51bWVyaWNfYnJhbmNoX29yZGVyc1ssXSwgc2QpXG5gYGAifQ== -->

```r
sapply(numeric_branch_orders[,], sd)
```

<!-- rnb-source-end -->


<!-- rnb-output-end -->

<!-- rnb-output-begin eyJkYXRhIjoiICBUb3RhbFJldmVudWUgTnVtYmVyT2ZPcmRlcnMgIEF2Z09yZGVyVmFsdWUgXG4gICAyMjI4NS4wODA2NiAgICAgICA2MC40NzM3NCAgICAgIDI0NC42NDk3NCBcbiJ9 -->

```
  TotalRevenue NumberOfOrders  AvgOrderValue 
   22285.08066       60.47374      244.64974 
```



<!-- rnb-output-end -->

<!-- rnb-chunk-end -->


<!-- rnb-text-begin -->


### Kurtosis


<!-- rnb-text-end -->


<!-- rnb-chunk-begin -->


<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1zb3VyY2UtYmVnaW4gZXlKa1lYUmhJam9pWUdCZ2NseHVjR0ZqYldGdU9qcHdYMnh2WVdRb1hDSmxNVEEzTVZ3aUtWeHVjMkZ3Y0d4NUtHNTFiV1Z5YVdOZlluSmhibU5vWDI5eVpHVnljeXdnYTNWeWRHOXphWE1zSUhSNWNHVWdQU0F5S1Z4dVlHQmdJbjA9IC0tPlxuXG5gYGByXG5wYWNtYW46OnBfbG9hZChcImUxMDcxXCIpXG5zYXBwbHkobnVtZXJpY19icmFuY2hfb3JkZXJzLCBrdXJ0b3NpcywgdHlwZSA9IDIpXG5gYGBcblxuPCEtLSBybmItc291cmNlLWVuZCAtLT5cbiJ9 -->


<!-- rnb-source-begin eyJkYXRhIjoiYGBgclxucGFjbWFuOjpwX2xvYWQoXCJlMTA3MVwiKVxuc2FwcGx5KG51bWVyaWNfYnJhbmNoX29yZGVycywga3VydG9zaXMsIHR5cGUgPSAyKVxuYGBgIn0= -->

```r
pacman::p_load("e1071")
sapply(numeric_branch_orders, kurtosis, type = 2)
```

<!-- rnb-source-end -->


<!-- rnb-output-end -->

<!-- rnb-output-begin eyJkYXRhIjoiICBUb3RhbFJldmVudWUgTnVtYmVyT2ZPcmRlcnMgIEF2Z09yZGVyVmFsdWUgXG4gICAgICAyMy42NTYwOSAgICAgICAxNi4xODEwMCAgICAgICA2MS44OTU2NiBcbiJ9 -->

```
  TotalRevenue NumberOfOrders  AvgOrderValue 
      23.65609       16.18100       61.89566 
```



<!-- rnb-output-end -->

<!-- rnb-chunk-end -->


<!-- rnb-text-begin -->


### Skewness


<!-- rnb-text-end -->


<!-- rnb-chunk-begin -->


<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1zb3VyY2UtYmVnaW4gZXlKa1lYUmhJam9pWUdCZ2NseHVjMkZ3Y0d4NUtHNTFiV1Z5YVdOZlluSmhibU5vWDI5eVpHVnljeXdnYzJ0bGQyNWxjM01zSUhSNWNHVWdQU0F5S1Z4dVlHQmdJbjA9IC0tPlxuXG5gYGByXG5zYXBwbHkobnVtZXJpY19icmFuY2hfb3JkZXJzLCBza2V3bmVzcywgdHlwZSA9IDIpXG5gYGBcblxuPCEtLSBybmItc291cmNlLWVuZCAtLT5cbiJ9 -->


<!-- rnb-source-begin eyJkYXRhIjoiYGBgclxuc2FwcGx5KG51bWVyaWNfYnJhbmNoX29yZGVycywgc2tld25lc3MsIHR5cGUgPSAyKVxuYGBgIn0= -->

```r
sapply(numeric_branch_orders, skewness, type = 2)
```

<!-- rnb-source-end -->


<!-- rnb-output-end -->

<!-- rnb-output-begin eyJkYXRhIjoiICBUb3RhbFJldmVudWUgTnVtYmVyT2ZPcmRlcnMgIEF2Z09yZGVyVmFsdWUgXG4gICAgICA0LjM4OTMwNSAgICAgICAzLjgxODUyMyAgICAgICA1Ljk3NDk4MSBcbiJ9 -->

```
  TotalRevenue NumberOfOrders  AvgOrderValue 
      4.389305       3.818523       5.974981 
```



<!-- rnb-output-end -->

<!-- rnb-chunk-end -->


<!-- rnb-text-begin -->


## Measures of Relationship

### Correlation


<!-- rnb-text-end -->


<!-- rnb-chunk-begin -->


<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1zb3VyY2UtYmVnaW4gZXlKa1lYUmhJam9pWUdCZ2NseHViV3h5WDNSbGMzUWdQQzBnYkcwb1ZHOTBZV3hTWlhabGJuVmxJSDRnVG5WdFltVnlUMlpQY21SbGNuTXJRWFpuVDNKa1pYSldZV3gxWlN0TmIyNTBhQ0FzSUdSaGRHRWdQU0JpY21GdVkyaGZiM0prWlhKektWeHVjM1Z0YldGeWVTaHRiSEpmZEdWemRDbGNibUJnWUNKOSAtLT5cblxuYGBgclxubWxyX3Rlc3QgPC0gbG0oVG90YWxSZXZlbnVlIH4gTnVtYmVyT2ZPcmRlcnMrQXZnT3JkZXJWYWx1ZStNb250aCAsIGRhdGEgPSBicmFuY2hfb3JkZXJzKVxuc3VtbWFyeShtbHJfdGVzdClcbmBgYFxuXG48IS0tIHJuYi1zb3VyY2UtZW5kIC0tPlxuIn0= -->


<!-- rnb-source-begin eyJkYXRhIjoiYGBgclxubWxyX3Rlc3QgPC0gbG0oVG90YWxSZXZlbnVlIH4gTnVtYmVyT2ZPcmRlcnMrQXZnT3JkZXJWYWx1ZStNb250aCAsIGRhdGEgPSBicmFuY2hfb3JkZXJzKVxuc3VtbWFyeShtbHJfdGVzdClcbmBgYCJ9 -->

```r
mlr_test <- lm(TotalRevenue ~ NumberOfOrders+AvgOrderValue+Month , data = branch_orders)
summary(mlr_test)
```

<!-- rnb-source-end -->


<!-- rnb-output-end -->

<!-- rnb-output-begin eyJkYXRhIjoiXG5DYWxsOlxubG0oZm9ybXVsYSA9IFRvdGFsUmV2ZW51ZSB+IE51bWJlck9mT3JkZXJzICsgQXZnT3JkZXJWYWx1ZSArIFxuICAgIE1vbnRoLCBkYXRhID0gYnJhbmNoX29yZGVycylcblxuUmVzaWR1YWxzOlxuICAgTWluICAgICAxUSBNZWRpYW4gICAgIDNRICAgIE1heCBcbi0xNDQ2NiAgIC0zNzIgICAgMjQ1ICAgIDYyMCAgMzc0MTAgXG5cbkNvZWZmaWNpZW50czpcbiAgICAgICAgICAgICAgICAgRXN0aW1hdGUgU3RkLiBFcnJvciB0IHZhbHVlIFByKD58dHwpICAgIFxuKEludGVyY2VwdCkgICAgLTY0NDAuNjU3NiAgODUyNi41MzA1ICAtMC43NTUgICAgMC40NTEgICAgXG5OdW1iZXJPZk9yZGVycyAgIDM2NC41NTAzICAgICAzLjE4NzggMTE0LjM1OSAgPCAyZS0xNiAqKipcbkF2Z09yZGVyVmFsdWUgICAgICAzLjE1MjEgICAgIDAuNzQxOSAgIDQuMjQ5ICAyLjllLTA1ICoqKlxuTW9udGggICAgICAgICAgICAgIDAuMjYzOSAgICAgMC40MzkwICAgMC42MDEgICAgMC41NDggICAgXG4tLS1cblNpZ25pZi4gY29kZXM6ICAwIOKAmCoqKuKAmSAwLjAwMSDigJgqKuKAmSAwLjAxIOKAmCrigJkgMC4wNSDigJgu4oCZIDAuMSDigJgg4oCZIDFcblxuUmVzaWR1YWwgc3RhbmRhcmQgZXJyb3I6IDMwOTkgb24gMjg5IGRlZ3JlZXMgb2YgZnJlZWRvbVxuTXVsdGlwbGUgUi1zcXVhcmVkOiAgMC45ODA5LFx0QWRqdXN0ZWQgUi1zcXVhcmVkOiAgMC45ODA3IFxuRi1zdGF0aXN0aWM6ICA0OTM2IG9uIDMgYW5kIDI4OSBERiwgIHAtdmFsdWU6IDwgMi4yZS0xNlxuIn0= -->

```

Call:
lm(formula = TotalRevenue ~ NumberOfOrders + AvgOrderValue + 
    Month, data = branch_orders)

Residuals:
   Min     1Q Median     3Q    Max 
-14466   -372    245    620  37410 

Coefficients:
                 Estimate Std. Error t value Pr(>|t|)    
(Intercept)    -6440.6576  8526.5305  -0.755    0.451    
NumberOfOrders   364.5503     3.1878 114.359  < 2e-16 ***
AvgOrderValue      3.1521     0.7419   4.249  2.9e-05 ***
Month              0.2639     0.4390   0.601    0.548    
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 3099 on 289 degrees of freedom
Multiple R-squared:  0.9809,	Adjusted R-squared:  0.9807 
F-statistic:  4936 on 3 and 289 DF,  p-value: < 2.2e-16
```



<!-- rnb-output-end -->

<!-- rnb-chunk-end -->


<!-- rnb-text-begin -->


# Statistical Test

## Total Revenue vs Number of Orders


<!-- rnb-text-end -->


<!-- rnb-chunk-begin -->


<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1zb3VyY2UtYmVnaW4gZXlKa1lYUmhJam9pWUdCZ2NseHVjMnh5WDNSbGMzUWdQQzBnYkcwb1ZHOTBZV3hTWlhabGJuVmxJSDRnVG5WdFltVnlUMlpQY21SbGNuTXNJR1JoZEdFZ1BTQmljbUZ1WTJoZmIzSmtaWEp6S1Z4dWMzVnRiV0Z5ZVNoemJISmZkR1Z6ZENsY2JtQmdZQ0o5IC0tPlxuXG5gYGByXG5zbHJfdGVzdCA8LSBsbShUb3RhbFJldmVudWUgfiBOdW1iZXJPZk9yZGVycywgZGF0YSA9IGJyYW5jaF9vcmRlcnMpXG5zdW1tYXJ5KHNscl90ZXN0KVxuYGBgXG5cbjwhLS0gcm5iLXNvdXJjZS1lbmQgLS0+XG4ifQ== -->


<!-- rnb-source-begin eyJkYXRhIjoiYGBgclxuc2xyX3Rlc3QgPC0gbG0oVG90YWxSZXZlbnVlIH4gTnVtYmVyT2ZPcmRlcnMsIGRhdGEgPSBicmFuY2hfb3JkZXJzKVxuc3VtbWFyeShzbHJfdGVzdClcbmBgYCJ9 -->

```r
slr_test <- lm(TotalRevenue ~ NumberOfOrders, data = branch_orders)
summary(slr_test)
```

<!-- rnb-source-end -->


<!-- rnb-output-end -->

<!-- rnb-output-begin eyJkYXRhIjoiXG5DYWxsOlxubG0oZm9ybXVsYSA9IFRvdGFsUmV2ZW51ZSB+IE51bWJlck9mT3JkZXJzLCBkYXRhID0gYnJhbmNoX29yZGVycylcblxuUmVzaWR1YWxzOlxuICAgTWluICAgICAxUSBNZWRpYW4gICAgIDNRICAgIE1heCBcbi0xNDU1NSAgIC01ODAgICAgLTI1ICAgIDc5OSAgMzc0MzMgXG5cbkNvZWZmaWNpZW50czpcbiAgICAgICAgICAgICAgIEVzdGltYXRlIFN0ZC4gRXJyb3IgdCB2YWx1ZSBQcig+fHR8KSAgICBcbihJbnRlcmNlcHQpICAgIC0yMDMuNzYzICAgIDIwNS4wNTcgIC0wLjk5NCAgICAwLjMyMSAgICBcbk51bWJlck9mT3JkZXJzICAzNjQuNzM3ICAgICAgMy4wODMgMTE4LjMxNSAgIDwyZS0xNiAqKipcbi0tLVxuU2lnbmlmLiBjb2RlczogIDAg4oCYKioq4oCZIDAuMDAxIOKAmCoq4oCZIDAuMDEg4oCYKuKAmSAwLjA1IOKAmC7igJkgMC4xIOKAmCDigJkgMVxuXG5SZXNpZHVhbCBzdGFuZGFyZCBlcnJvcjogMzE4NiBvbiAyOTEgZGVncmVlcyBvZiBmcmVlZG9tXG5NdWx0aXBsZSBSLXNxdWFyZWQ6ICAwLjk3OTYsXHRBZGp1c3RlZCBSLXNxdWFyZWQ6ICAwLjk3OTYgXG5GLXN0YXRpc3RpYzogMS40ZSswNCBvbiAxIGFuZCAyOTEgREYsICBwLXZhbHVlOiA8IDIuMmUtMTZcbiJ9 -->

```

Call:
lm(formula = TotalRevenue ~ NumberOfOrders, data = branch_orders)

Residuals:
   Min     1Q Median     3Q    Max 
-14555   -580    -25    799  37433 

Coefficients:
               Estimate Std. Error t value Pr(>|t|)    
(Intercept)    -203.763    205.057  -0.994    0.321    
NumberOfOrders  364.737      3.083 118.315   <2e-16 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 3186 on 291 degrees of freedom
Multiple R-squared:  0.9796,	Adjusted R-squared:  0.9796 
F-statistic: 1.4e+04 on 1 and 291 DF,  p-value: < 2.2e-16
```



<!-- rnb-output-end -->

<!-- rnb-chunk-end -->


<!-- rnb-text-begin -->


## Total Revenue vs Average Order Value


<!-- rnb-text-end -->


<!-- rnb-chunk-begin -->


<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1zb3VyY2UtYmVnaW4gZXlKa1lYUmhJam9pWUdCZ2NseHVjMnh5WDNSbGMzUWdQQzBnYkcwb1ZHOTBZV3hTWlhabGJuVmxJSDRnUVhablQzSmtaWEpXWVd4MVpTQXNJR1JoZEdFZ1BTQmljbUZ1WTJoZmIzSmtaWEp6S1Z4dWMzVnRiV0Z5ZVNoemJISmZkR1Z6ZENsY2JtQmdZQ0o5IC0tPlxuXG5gYGByXG5zbHJfdGVzdCA8LSBsbShUb3RhbFJldmVudWUgfiBBdmdPcmRlclZhbHVlICwgZGF0YSA9IGJyYW5jaF9vcmRlcnMpXG5zdW1tYXJ5KHNscl90ZXN0KVxuYGBgXG5cbjwhLS0gcm5iLXNvdXJjZS1lbmQgLS0+XG4ifQ== -->


<!-- rnb-source-begin eyJkYXRhIjoiYGBgclxuc2xyX3Rlc3QgPC0gbG0oVG90YWxSZXZlbnVlIH4gQXZnT3JkZXJWYWx1ZSAsIGRhdGEgPSBicmFuY2hfb3JkZXJzKVxuc3VtbWFyeShzbHJfdGVzdClcbmBgYCJ9 -->

```r
slr_test <- lm(TotalRevenue ~ AvgOrderValue , data = branch_orders)
summary(slr_test)
```

<!-- rnb-source-end -->


<!-- rnb-output-end -->

<!-- rnb-output-begin eyJkYXRhIjoiXG5DYWxsOlxubG0oZm9ybXVsYSA9IFRvdGFsUmV2ZW51ZSB+IEF2Z09yZGVyVmFsdWUsIGRhdGEgPSBicmFuY2hfb3JkZXJzKVxuXG5SZXNpZHVhbHM6XG4gICBNaW4gICAgIDFRIE1lZGlhbiAgICAgM1EgICAgTWF4IFxuIC05OTk5ICAtODk1NyAgLTcwMjUgIC0zMTgyIDE4MTg5MiBcblxuQ29lZmZpY2llbnRzOlxuICAgICAgICAgICAgICAgIEVzdGltYXRlIFN0ZC4gRXJyb3IgdCB2YWx1ZSBQcig+fHR8KSAgICBcbihJbnRlcmNlcHQpICAgMTAwMTcuMDA4OSAgMjI3Ni42MDg4ICAgNC40MDAgMS41MmUtMDUgKioqXG5BdmdPcmRlclZhbHVlICAgIC0wLjA5ODEgICAgIDUuMzM5OCAgLTAuMDE4ICAgIDAuOTg1ICAgIFxuLS0tXG5TaWduaWYuIGNvZGVzOiAgMCDigJgqKirigJkgMC4wMDEg4oCYKirigJkgMC4wMSDigJgq4oCZIDAuMDUg4oCYLuKAmSAwLjEg4oCYIOKAmSAxXG5cblJlc2lkdWFsIHN0YW5kYXJkIGVycm9yOiAyMjMyMCBvbiAyOTEgZGVncmVlcyBvZiBmcmVlZG9tXG5NdWx0aXBsZSBSLXNxdWFyZWQ6ICAxLjE2ZS0wNixcdEFkanVzdGVkIFItc3F1YXJlZDogIC0wLjAwMzQzNSBcbkYtc3RhdGlzdGljOiAwLjAwMDMzNzUgb24gMSBhbmQgMjkxIERGLCAgcC12YWx1ZTogMC45ODU0XG4ifQ== -->

```

Call:
lm(formula = TotalRevenue ~ AvgOrderValue, data = branch_orders)

Residuals:
   Min     1Q Median     3Q    Max 
 -9999  -8957  -7025  -3182 181892 

Coefficients:
                Estimate Std. Error t value Pr(>|t|)    
(Intercept)   10017.0089  2276.6088   4.400 1.52e-05 ***
AvgOrderValue    -0.0981     5.3398  -0.018    0.985    
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 22320 on 291 degrees of freedom
Multiple R-squared:  1.16e-06,	Adjusted R-squared:  -0.003435 
F-statistic: 0.0003375 on 1 and 291 DF,  p-value: 0.9854
```



<!-- rnb-output-end -->

<!-- rnb-chunk-end -->


<!-- rnb-text-begin -->


## Total Revenue vs Month


<!-- rnb-text-end -->


<!-- rnb-chunk-begin -->


<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1zb3VyY2UtYmVnaW4gZXlKa1lYUmhJam9pWUdCZ2NseHVjMnh5WDNSbGMzUWdQQzBnYkcwb1ZHOTBZV3hTWlhabGJuVmxJSDRnVFc5dWRHZ2dMQ0JrWVhSaElEMGdZbkpoYm1Ob1gyOXlaR1Z5Y3lsY2JuTjFiVzFoY25rb2MyeHlYM1JsYzNRcFhHNWdZR0FpZlE9PSAtLT5cblxuYGBgclxuc2xyX3Rlc3QgPC0gbG0oVG90YWxSZXZlbnVlIH4gTW9udGggLCBkYXRhID0gYnJhbmNoX29yZGVycylcbnN1bW1hcnkoc2xyX3Rlc3QpXG5gYGBcblxuPCEtLSBybmItc291cmNlLWVuZCAtLT5cbiJ9 -->


<!-- rnb-source-begin eyJkYXRhIjoiYGBgclxuc2xyX3Rlc3QgPC0gbG0oVG90YWxSZXZlbnVlIH4gTW9udGggLCBkYXRhID0gYnJhbmNoX29yZGVycylcbnN1bW1hcnkoc2xyX3Rlc3QpXG5gYGAifQ== -->

```r
slr_test <- lm(TotalRevenue ~ Month , data = branch_orders)
summary(slr_test)
```

<!-- rnb-source-end -->


<!-- rnb-output-end -->

<!-- rnb-output-begin eyJkYXRhIjoiXG5DYWxsOlxubG0oZm9ybXVsYSA9IFRvdGFsUmV2ZW51ZSB+IE1vbnRoLCBkYXRhID0gYnJhbmNoX29yZGVycylcblxuUmVzaWR1YWxzOlxuICAgTWluICAgICAxUSBNZWRpYW4gICAgIDNRICAgIE1heCBcbi0xNzc3MSAtMTA4MDYgIC01NDYyICAgMTQ0NSAxNjkyOTIgXG5cbkNvZWZmaWNpZW50czpcbiAgICAgICAgICAgICAgRXN0aW1hdGUgU3RkLiBFcnJvciB0IHZhbHVlIFByKD58dHwpICAgIFxuKEludGVyY2VwdCkgLTMuMjQ4ZSswNSAgNS40NTdlKzA0ICAtNS45NTEgNy42NWUtMDkgKioqXG5Nb250aCAgICAgICAgMS43MTllKzAxICAyLjgwMWUrMDAgICA2LjEzNSAyLjc3ZS0wOSAqKipcbi0tLVxuU2lnbmlmLiBjb2RlczogIDAg4oCYKioq4oCZIDAuMDAxIOKAmCoq4oCZIDAuMDEg4oCYKuKAmSAwLjA1IOKAmC7igJkgMC4xIOKAmCDigJkgMVxuXG5SZXNpZHVhbCBzdGFuZGFyZCBlcnJvcjogMjEwMTAgb24gMjkxIGRlZ3JlZXMgb2YgZnJlZWRvbVxuTXVsdGlwbGUgUi1zcXVhcmVkOiAgMC4xMTQ1LFx0QWRqdXN0ZWQgUi1zcXVhcmVkOiAgMC4xMTE1IFxuRi1zdGF0aXN0aWM6IDM3LjY0IG9uIDEgYW5kIDI5MSBERiwgIHAtdmFsdWU6IDIuNzdlLTA5XG4ifQ== -->

```

Call:
lm(formula = TotalRevenue ~ Month, data = branch_orders)

Residuals:
   Min     1Q Median     3Q    Max 
-17771 -10806  -5462   1445 169292 

Coefficients:
              Estimate Std. Error t value Pr(>|t|)    
(Intercept) -3.248e+05  5.457e+04  -5.951 7.65e-09 ***
Month        1.719e+01  2.801e+00   6.135 2.77e-09 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 21010 on 291 degrees of freedom
Multiple R-squared:  0.1145,	Adjusted R-squared:  0.1115 
F-statistic: 37.64 on 1 and 291 DF,  p-value: 2.77e-09
```



<!-- rnb-output-end -->

<!-- rnb-chunk-end -->


<!-- rnb-text-begin -->


## Overall Statistical Test


<!-- rnb-text-end -->


<!-- rnb-chunk-begin -->


<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1zb3VyY2UtYmVnaW4gZXlKa1lYUmhJam9pWUdCZ2NseHViV3h5WDNSbGMzUWdQQzBnYkcwb1ZHOTBZV3hTWlhabGJuVmxJSDRnVG5WdFltVnlUMlpQY21SbGNuTXJRWFpuVDNKa1pYSldZV3gxWlN0TmIyNTBhQ0FzSUdSaGRHRWdQU0JpY21GdVkyaGZiM0prWlhKektWeHVjM1Z0YldGeWVTaHRiSEpmZEdWemRDbGNibUJnWUNKOSAtLT5cblxuYGBgclxubWxyX3Rlc3QgPC0gbG0oVG90YWxSZXZlbnVlIH4gTnVtYmVyT2ZPcmRlcnMrQXZnT3JkZXJWYWx1ZStNb250aCAsIGRhdGEgPSBicmFuY2hfb3JkZXJzKVxuc3VtbWFyeShtbHJfdGVzdClcbmBgYFxuXG48IS0tIHJuYi1zb3VyY2UtZW5kIC0tPlxuIn0= -->


<!-- rnb-source-begin eyJkYXRhIjoiYGBgclxubWxyX3Rlc3QgPC0gbG0oVG90YWxSZXZlbnVlIH4gTnVtYmVyT2ZPcmRlcnMrQXZnT3JkZXJWYWx1ZStNb250aCAsIGRhdGEgPSBicmFuY2hfb3JkZXJzKVxuc3VtbWFyeShtbHJfdGVzdClcbmBgYCJ9 -->

```r
mlr_test <- lm(TotalRevenue ~ NumberOfOrders+AvgOrderValue+Month , data = branch_orders)
summary(mlr_test)
```

<!-- rnb-source-end -->


<!-- rnb-output-end -->

<!-- rnb-output-begin eyJkYXRhIjoiXG5DYWxsOlxubG0oZm9ybXVsYSA9IFRvdGFsUmV2ZW51ZSB+IE51bWJlck9mT3JkZXJzICsgQXZnT3JkZXJWYWx1ZSArIFxuICAgIE1vbnRoLCBkYXRhID0gYnJhbmNoX29yZGVycylcblxuUmVzaWR1YWxzOlxuICAgTWluICAgICAxUSBNZWRpYW4gICAgIDNRICAgIE1heCBcbi0xNDQ2NiAgIC0zNzIgICAgMjQ1ICAgIDYyMCAgMzc0MTAgXG5cbkNvZWZmaWNpZW50czpcbiAgICAgICAgICAgICAgICAgRXN0aW1hdGUgU3RkLiBFcnJvciB0IHZhbHVlIFByKD58dHwpICAgIFxuKEludGVyY2VwdCkgICAgLTY0NDAuNjU3NiAgODUyNi41MzA1ICAtMC43NTUgICAgMC40NTEgICAgXG5OdW1iZXJPZk9yZGVycyAgIDM2NC41NTAzICAgICAzLjE4NzggMTE0LjM1OSAgPCAyZS0xNiAqKipcbkF2Z09yZGVyVmFsdWUgICAgICAzLjE1MjEgICAgIDAuNzQxOSAgIDQuMjQ5ICAyLjllLTA1ICoqKlxuTW9udGggICAgICAgICAgICAgIDAuMjYzOSAgICAgMC40MzkwICAgMC42MDEgICAgMC41NDggICAgXG4tLS1cblNpZ25pZi4gY29kZXM6ICAwIOKAmCoqKuKAmSAwLjAwMSDigJgqKuKAmSAwLjAxIOKAmCrigJkgMC4wNSDigJgu4oCZIDAuMSDigJgg4oCZIDFcblxuUmVzaWR1YWwgc3RhbmRhcmQgZXJyb3I6IDMwOTkgb24gMjg5IGRlZ3JlZXMgb2YgZnJlZWRvbVxuTXVsdGlwbGUgUi1zcXVhcmVkOiAgMC45ODA5LFx0QWRqdXN0ZWQgUi1zcXVhcmVkOiAgMC45ODA3IFxuRi1zdGF0aXN0aWM6ICA0OTM2IG9uIDMgYW5kIDI4OSBERiwgIHAtdmFsdWU6IDwgMi4yZS0xNlxuIn0= -->

```

Call:
lm(formula = TotalRevenue ~ NumberOfOrders + AvgOrderValue + 
    Month, data = branch_orders)

Residuals:
   Min     1Q Median     3Q    Max 
-14466   -372    245    620  37410 

Coefficients:
                 Estimate Std. Error t value Pr(>|t|)    
(Intercept)    -6440.6576  8526.5305  -0.755    0.451    
NumberOfOrders   364.5503     3.1878 114.359  < 2e-16 ***
AvgOrderValue      3.1521     0.7419   4.249  2.9e-05 ***
Month              0.2639     0.4390   0.601    0.548    
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 3099 on 289 degrees of freedom
Multiple R-squared:  0.9809,	Adjusted R-squared:  0.9807 
F-statistic:  4936 on 3 and 289 DF,  p-value: < 2.2e-16
```



<!-- rnb-output-end -->

<!-- rnb-chunk-end -->


<!-- rnb-text-begin -->


# Diagnostic Exploratory Data Analysis

## Test of Linearity


<!-- rnb-text-end -->


<!-- rnb-chunk-begin -->


<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1zb3VyY2UtYmVnaW4gZXlKa1lYUmhJam9pWUdCZ2NseHVjR3h2ZENodGJISmZkR1Z6ZEN3Z2QyaHBZMmdnUFNBeEtWeHVZR0JnSW4wPSAtLT5cblxuYGBgclxucGxvdChtbHJfdGVzdCwgd2hpY2ggPSAxKVxuYGBgXG5cbjwhLS0gcm5iLXNvdXJjZS1lbmQgLS0+XG4ifQ== -->


<!-- rnb-source-begin eyJkYXRhIjoiYGBgclxucGxvdChtbHJfdGVzdCwgd2hpY2ggPSAxKVxuYGBgIn0= -->

```r
plot(mlr_test, which = 1)
```

<!-- rnb-source-end -->


<!-- rnb-output-end -->

<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1wbG90LWJlZ2luIGV5Sm9aV2xuYUhRaU9qTXVOekE0TXl3aWQybGtkR2dpT2pZc0ltUndhU0k2TFRFc0luTnBlbVZmWW1Wb1lYWnBiM0lpT2pFc0ltTnZibVJwZEdsdmJuTWlPbHRkZlE9PSAtLT5cblxuPGltZyBzcmM9XCJkYXRhOmltYWdlL3BuZztiYXNlNjQsaVZCT1J3MEtHZ29BQUFBTlNVaEVVZ0FBQWtBQUFBRmpDQU1BQUFEaWxFUUJBQUFBb2xCTVZFVUFBQUFBQURvQUFHWUFPam9BT3BBQVptWUFaclk2QUFBNkFEbzZBR1k2T2dBNk9qbzZPbVk2T3BBNmtMWTZrTnRtQUFCbUFEcG1BR1ptT2dCbVpnQm1aanBtWm1abWtKQm10clptdHYrUU9nQ1FPanFRT21hUVpnQ1FrR2FRdHBDUXR2K1EyOXVRMi8rMlpnQzJ0bWEyMjVDMi83YTIvOXUyLy8rK3ZyN2JrRHJia0pEYjI1RGIvN2JiLzl2Yi8vL2ZVMnYvdG1iLzI1RC8vN2IvLzl2Ly8vOExCb1BjQUFBQUNYQklXWE1BQUE3REFBQU93d0hIYjZoa0FBQVV1VWxFUVZSNG5PMmRDM3VqeGhXRzhkYVZkNXVtMHFadEVpbHQwcG9tZFdoYUw1TDQvMyt0Yzc4QXcyVU9Bd2krOTFtdkpSbG1CbmgxNXNJQVdRVUFnV3pwQW9ESEJnSUJFaEFJa0lCQWdBUUVBaVFnRUNBQmdRQUpDQVJJUUNCQUFnSUJFaEFJa0lCQWdBUUVBaVFnRUNBQmdRQUpDQVJJUUNCQUFnSUJFaEFJa0lCQWdBUUVBaVFnRUNBQmdRQUpDQVJJUUNCQUFnSUJFaEFJa0lCQWdBUUVBaVFnRUNBQmdRQUpDQVJJUUNCQUFnSUJFaEFJa0lCQWdBUUVBaVFnRUNBQmdRQUpDQVJJUUNCQUFnSUJFaEFJa0lCQWdBUUVBaVFnRUNBQmdRQUpDQVJJUUNCQUFnSUJFaEFJa0lCQWdBUUVBaVFnRUNBQmdRQUpDQVJJUUNCQUFnSUJFdnNUNkg3SkJNZVd2OTFPWi9XcWZIcnQrR3VRWEthZG5jV3lwZnJ4YVV2NmNkbWpRQWYrcTh3NmJZZ1Y2UG5kWDc1bEhRajAyQ2lCMUs4UUVHZ2d1eFZJSHV0QzFXWFhGMTd2cU1QTlBuejY4ZWxWdkJILzVlS1A0clZhVUt6Q2Z6RWI3RWVPUUd4WjhUbURmYVN6MFVuUHZjMEoyYTFBNGxmQmp1WDE1U2hsS0ZYTEpmL3d4bDQ3QXVWcVNTSEZXZGQrTXAzOCtUZjdrUytRalVBNkc1UDBRcHVlZ3QwS1ZJaUF3OE5DK2VHTi9STi9rekdHdTVCYmdXNmZYMlc4WWEvMWdpSUY5cHFsNEg3VUxwREp4aVE5ejViT3doNEZVaDBsM1JwaGgvVjJraGJ3d3kyRktOMHFqRWNZV2NIcEJjM0NmREhIb0Z5bjdRcGtzakZKejdyQmFkbWpRQWQrTkhrWUtuV25XMW9sRDNmUkVJZzFYRDc4TENPUVhsREFxalllY2J5UDJpS1F5YWFBUUJ0QVZtRWxiOVQ2aDFMVldvMElKQ29lVllYcEJjWHY4c012dW8rbFAyb1hTR2VEQ0xRRlZCc29sNjFpNXcraWh0SnRvSUlMZExRVlQ1bFpnZXp2YjNYdFpkeHFid09wYkV6U3FiZHhSbllyME8zRXU5ZjhXREtWUkZEUVFZZC95THRLOTh2ek82dWV6akw0c0lqRkc5RnFRWmxVbmgzVXU3STlBaDFsQTFwblk1SmVaTVBUc0Z1QldNdm1LTWVCWklESk1oT1M5R0FOc3liN1hyYUJubDUxQlNjWGxNak91L3VSSnhBVDdQazkxK05BSWxoaEhBZ0FEd2dFU0VBZ1FBSUNBUklRQ0pDQVFJQUVCQUlrSmhZb0F4dGhLWUdtVFE0c0JRUUNKQ0FRSUFHQkFBa0lCRWhBSUVBQ0FnRVNFQWlRZ0VDQUJBUUNKR1lXYVB3SU9GZzNpRUNBQkFRQ0pDQVFhSUhmTUVSY0pTbXVFYm1kTXZkdU5CNFFDRFRodDRtNGZoU1hKeFg4bWpmMlMxN2kxR3k4UWlEUXBCUTNwRGxmdjM3bkx0MitlYXV1bi9qVmFsblZPSElRQ0xURHpGRUNxVi82b1BtSERnS0JWdTZYbzd6anlOTnIrUXlCd0Vqa3ZhNVlJL3BQUHlBQ2dkSEkyNE53V0FNSWJTQXdFdVVQRHp1cys4VnJNL1RDd0FnS2NiWkozR0tFRHdCaEhBZ2tBd0lCRWhBSWtJQkFnQVFFQWlRZ0VDQUJnUUFKQ0FSSVFDQkFBZ0lCRWhBSWtJQkFnQVFFQWlRZ0VDQUJnUUFKQ0FSSTROcDRRQUlSQ0pDQVFJQUVCQUlrSUJBZ0FZRUFpVVFDM1MreXI2V2ZkazFNRHF5V05BS0pCeDF6U3YyQ2xCeFlMMGtFNHBjeUtvckFGV2tRYUNNa0VVZytWVjFRQmlveENMUVJFSUVBaVZSdElCV0MwQWJhT29sNlliZVQ3SVhScjhrSDZ3YmpRSUFFQkFJa0lnVGlkejhyT21vbkRnWVM5MEtFUVBueisvWGxVT1dIOE1JWVNOd040d1hpZ3p3bHYzdFZNTHFnRzc4ajRnVEttVHhGV0NBTUpPNkhtQ3JzY0RzOXY5OU80U29NRVdnL1JEV2lzNmZYKzZXakNZU0J4UDJBZ1VSQUF1TkFnQVFFQWlSR0NxU3JwczVCd2dvRGlmc0JNeElCQ2N3SEFpVGl1dkU5VlZoNElCR1hObStOdUhOaHhjRjVJRkFUUktEOUVITXE0MWp4WjlpRjFPQmdJSEUzeEowTDQ0OGZrNDhnQzRDQnhMMHdYaUR4TUUzK1dPZ3VnYWJMRjZ5YmlEWVFQdzJmSHp1cnNBbnpCZXNtcGh1ZkgzZ1YxVFdPaUlIRTNZQ0JSRUFDQTRtQVJFd3ZyUGRjR0dZazdvZm9DTlF4SlJvUmFFZkVWMkhkVjJWZ0lIRW54QXZVRllJd2tMZ2I0Z1hxdUNwanluekJ1b2tXcU91cWpDbnpCZXNtdmhmV09SQmRzQVZFTXlnVXB5RFFSa2cwa1BqMHFrSVVCTm80Q1FjUzd4Yys2UU1DYlpza2srcjFRQ0tmZWdhQnRrMUVCSkpqT3lXcnBVS1lnY1Q4QUlFMlRzeDhJTm45NnB5UnFMUUpuN1NIUUJzaGJrWWlwM01nVVE5RjN5OFFhTnZFelVqazVKaFFCaUxiUUR5NkZCMXRvQ256QmVzbXBoc3Z1bUtrK0FPQk5nTnVyZ0JJUUNCQVltYUJjR256MWhnOUVuMGNNS1YxeW56QnVubVVLZ3d4YTZVOGlFQlo3eW93YkJtaWJ1L1MvNmlENmZKMWx1NWFwOTh3a0lTNDI3djBQZXBnd256VjBqekFkS3pUYnhoSVE5eTVzSjVISFV5WnIxdzYwLzkxSmdlQjVpZE9vSjVISFV5WnIxd2FBcTJWbUNxczkxRUhVK2FybHU2cHd0QUdXb3FvUm5Udm93NG16TmRadW5NZDlNS1dZVFBkZUxBTUR5SVFBc3hhaVp6TzhmeWVCeTU2bnpwZnNHNWlKcFE5dlJhOEVVMHlLSVZBaUZJTEVEZWx0ZWk0NG12aWZNY2xDWVBtSm00Y2lBczB6MERpOEtpQ29hQkZpSTlBczB5cUh4RlZJTkFpUkxlQnpEMmswdVFySTg4WUtUWWowR00xNWFJbjFkTXV5dWpMMTV1M09IVzBXdmNSZXJDbTNDckhnY1FSRmljdnNqRzdjNkFZNno1Qzh3WlMrbmVKSU5CL1VqV2lNM2ZxZEhnQ2RlVEdyN3lxbTdWNEUzeVhSZ3RVcU1uUXdZdVd5ZmxtbFNPUWNhaXhRdXpHVTQ3UVdHY2pIQThVTDBtMU80V3NZd1hpTitYZy9hOHlDOTEvTlM1ZjIrRHhJay85cFZxaWNqU0x5ems2ZUkxWk1jcngxcFhTVkxzRGQ4VVhsL1kwQm1jbVRzTGZUdWRpNGtaMDFvMm5rMXc3a3dwTmRZU0dsM240cXBHcUJxSnRBb05xeVg0Sk1DQ053Wm1KRXhqM3kxY1piVEpIUGQ4ZWY1UStUc2pKbER0eEJrVldCek1KbENpbGtCNERSZWt1MnVBRjViMWQ4dDdxYStUVGVvWUlKRU9RVTRHSkFCUWpVQ3lQSU5CSVBXSy9TL1dpRFY1UUNkUTNDRDMyYVQxc085Z21ocnhwM3gweUdFVUlGTC9UVXJhQnVrdFZTMm5pS0VJaFRxQ2VDbXo4c3pJY1VWcVVzUTJoU2paK01yc0xCd3hKTm5PT05paFpMeXhRcXJWb0VpYUpRQU1lKy8zcnIxWGwvL0RQK00rWEwrd25zKys5SDc1czVxOGpsdi9Tbmw3OU0vUFQ5YmNGZnZRMk5INVdVTGIrbitrRmlubGFUMi83cDlKaml1M08xNytkT2xqVk01dTZRek00eUhSV083TU9IMDdLNkFoa0QybkhRR0xNMDNwNkJkSU90U1puUHc0ZEl1L0VHdWxRdVdVSVY0aWpxcDNkQ0RTVXFLZjFOSnhweEtCUU1acUhVWTg1eWwvaGIvKzRWa1YvT21OVERHL0JnNUJJb0xqa2VnTlFhTDM2bjZ4dXRzOXZsMnNMWXNPbDhES2JzS2UrNmlrQ1lWWWxVRlVMT3BYOUZUeFdXZFpzNldUdXoraUpSY0VpNnpGTUo2bkhyWHFtWWwwQytXZkNhdldYMWFHV1RyMTJhd2swVTdSOG5CK2IxTU5XUFZPeE1vRXExeUh6VGxkRnpkbEJUbE1ucTMvWXlJL3NUOTJpcW1wUmVtZXNUeUNya0ZyTzZZTTFWalZObmQ1d1F6M1FUcUo3ZDhaampRSlY3akV5NGFmcUVxaVorTlRIR0syZGRsWXFrTHVrYmJ1MkhNUjJWMXBpeEtpdzBiYndZQ3YzRmFEV0wxRGRuYmlxcWZYd2g5WWRiT1h3bFNNU2Vnd2VRU0MzUXB0eUtrL29VSk5xcS82VnQ5Vnhld0NCcHZqQ3R2VHN3NGM2clVBYmEweXRYNkJKdnJDcTkrU2xCSUdtWVBVQ1RiUy9zNnB5QjVLN1V5WTUyN2N5QkZvaTN3a3FzZWJaMlBDaEp0V2FmU3VqRGJSQXZsUGszaktLdEV4M2FQbGUySVFsV0wxQUUzNWhSNmVVOGtndmFkR1VNWEQ5QWsyNHEwZW1sTEt1V2JJZW03UVY5Z0FDell0N0VzWCtQM2t1Q2RPZU4zTUk1R01pUS9jVXlDbXlnVUN6NURzdlp0KzJkUHVUNUxNSU8yc0RKU0RZR05JSHRtM2djZG9TVkV2dWcxMzF3aExRTVFDay9sZS9OOW9MbTVMOUNEU3NkYXpjMnRod2NVSjJJNUFUZFRydGFFdy9BcDNNTEpBM1MzNU9zc0QvNFJVMlVzV2taaThSeUpIbStpa1RkK3JqbDlaZVh6TGE3WXAzei80RUtwazRtZExtOXZtMXVuNmszV3R0NSt4RklOT295WjkrK3ZSVzNYOFExcFQ4TGhFNVFoQ0JSQUtOdkVQWkhKaEd6WlVKSks3ZGwrTHdLQVNpU1NQUTJEdVV6UW9YaU5kYk1nbzV0NklCRVNRUktPYitRUFBCQlJMd3VvdjQyRE9RUktEd0hjcWlrcHNZVjZEckN4cEFOSFlhZ1VwV3JQdmYzdUFQbVZSdG9QRjNLSnNORVlFSzhieWhRclQwSVJHQlJMMndxRHVVN1k0dGpIYnZaaHhvaFd6aWZCc0VXb3h0blBIZnowRGlrcGhUYnZmTFdiemord1VDaFZuMVFPTDgyRk51dkhmQjMvSE9LUVFLc3U1dS9QeVlVMjdYUC83NVhGMi9mcTl1Mzd5aERSUm0zUU9KeThEanp2MkhmMTVzQkVJdkxBZ2lVQU94UzRxamFBUGRUdUhoallkamh3T0pTeUJPdWJHNml3dkVXME9od1B4NFlDQnhEdVFwRXpudWZlU25VYll6aHdUalFETmdUN2toQXMyZTd4YXdwOXhFRzZqTXFJOHNYaEVZU0FRa01KQUlTS0FiRDBoZ0lCR1FRQVFDSkRDUUNFak1QSkM0MkxYeElCRVlCd0lrSUJBZ3NkaEFJdGdJU1FUcUgwZ2taNUVRbE1Obm9sdERqVmgyUURlZW1rVktVQTZmK1FVYU1KQkl6U0lsS0ljUEl0QklVQTZmK1FVYU1KQkl6aUloS0lmUEFnTDF6MGlrWjVFT2xNTm5DWUhXbXNVZ1VBNGZDRFFTbE1ObkNZSDRKRTdSRENyUUM0dG1XK1VZMTRoK2VtWE5JSDQ5NWhpQndKWVozNDIvWDFnVEdnSUJTY3hBWXY3OERvR0FKR29nTVQ5QUlDQVoxd1pTMnR4TzRmUHhZRitNN1lYSlN1eCtnVUJBc0pZK0pYaFFJZ1RDVXdTQUJRSUJFaEFJa0lCQWdBUUVBaVRRQ3dNa1VndTB5RjJYNUx5M2c1dDl4NHRrcUFkUURTbEQwc0xJY2lUYUtZa0ZLbGx4eXRrTk1nL2NOZGwzdkVqRzdTUkdXNGVVSVdsaFZEa1M3WlMwQXNubVVuNUlta2tUZmMySXliN2pSYnBDeU9zdmg1UWhhV0ZVT1ZMdGxMUUNxZHVZem4zZW96alVzdTk0a2FvTVpYWVVoMnhJR1ZJV1JwY2oxVTVKTEpBSW03UGZ1elQvaXRYMlJ5ZjdqaGNKaXlFRkdsQ0d4SVdSQ1NmYUtXa0ZrdlhwM0kyZzI0bGZOWklmYmZZZEx4S1dReHlKSVdWSVhCaFJqbFE3WllzQ3Fidy92RUVnV3c3ejhxRUVXcWdLazNtL25GR0YyWEpJcHQ4cG0yeEV5N3cvdmk3WmlLNjBRQXMzb2l0Zm9NbDN5aGE3OFhJL3NOMjJhRGRlSGJqRnUvR2V5TlB2bEUwT0pJcGR3TnFMeXc0a3FtLys0Z09KdWhlV1pxZWtQcFZSTFBJQWlkeGNBS216NzNpUkRGVjFEQ2xEMHNLb2NxVFpLVGlaQ2toQUlFQUNBZ0VTRUFpUWdFQ0FCQVFDSkNBUUlBR0JBQWtJQkVoQUlFQUNBZ0VTRUFpUWdFQ0FCQVFDSkNBUUlBR0JBQWtJQkVoQUlFQUNBZ0VTRUFpUWdFQ0FCQVFDSkNBUUlBR0JBQWtJQkVoQUlFQUNBZ0VTRUVqQnJ4em5uTVZ6R1V2MTR4TzQ3NEIra3VNdWdVQ0tuTjhCVHNPVmFORUNBaldCUUFvSUZBY0VVaGlCbUE3WEYxbWQ4Y2RUeTF1YnlodWYvQ2dFVXJkcVlxL1ZEVlBZR3NJaDhaOWVRYVN4QTdFZ2tNSVZ5RWFnZ21seWZXRkM1Qi9lcWxMZU8rZCtPY2psK1MyYitBS3VRSG9GWVZtNUE0TWdrS0pWb051SkI1TlMzejB3VjNkaFlqS3h2OXcrdjhwdzVBaGtWbGpteHFJTEFJRVVxaGQyOWdRcWRaMWw3MVpYVmM1ZitITUVQSUhNQ3VvQkZkc0hBaWxhSTFDcCsvYUZLeEMvM1dBdTIwY2Zmdllqa0ZtQlZYUm9BKzJLZG9GMHQ4dUxRT3pkTCt5UG9scXJWV0YrUHkxZjVBN3I4d0tCRklFMmtJb2g2ZzdLU29qYjZWdmVwaFkzb3RkVjJGSFZYRzdRMlVQL0hnSXBhZ0lkWlFOYUtNTURDWDlSbWp1WTV2ekJiVEw0Wkh6SjgvM3kvTTRxcmJOWndkdzFkK3RBSUlVbkVET0U5ZEwxT0pCOFdwSVpCNnAwLzF6Y0U1ZkpJcFhMc3UvMU9KQU1UWXZjNEhoMklCQWdBWUVBQ1FnRVNFQWdRQUlDQVJJUUNKQ0FRSUJFS29HYWc3RDN5L2NuZGFiSU9jL296aHNWQTNKeWllTWtoYmhmMUlPTzNNbGlEbko4dWYwdnpyT1JqdTJ6ZThZTkUrYkJiUnFTdHQ0U05aZEVNbWlnbSsxUm1YR1p0ZTJGMGc2M2k5a0ZvNWxQSVBuY2N2bFl6dmJGaEVCaXFZa20wckNkSjVJYkxWQ1JpZE5jaDBwTjZMRHZIVVlKZFB2ODE4RHArV0ZwNnozaTdwbWhBc210ejlzRThzN1hsSUhkMU1sc0Fxa1BoZ25rZnM4STNDKy9FOW1ORlVnVlVwN1FPSHZ2SFVZSlZJano5dDE1ZGFWOU84azk0bTdLUUlGK0x5TEw3WnUvOUFsMHYwUjhiUk1LZEgzaGRkYVJSK2l6ZVd5ZUZxZ1U5UlQvRzlzc096VlVteVAyVTZHVzBUTkkxV3pSMjRtbnF6YmNtMFphaDZWV3FObURlbUd2VU5lWDcxN3NqRldSOXVjZldRV3JueHBhUFAvMmtubnYzK1VDOXNTR3Q1NWZHYm5mRlZZU3NXbmVkRmlSd3RDMGM3SC9wR2RkVTJucmViTnNjekhKN2ZudmZKK1czajRVKy8rL3ArL2tJZUpsR0gyZ2t3b2tEanJmSmV4SDdTaTFaZklrOWtHZGVMSlRROTBJcEdhSG1obWtlcmJvN1NSUGJqYW1rVFpncThvTVhJR2NRb2szWWsyYk50dUhKaHFVK2p5WCs1N3ZaRFBCMVZ1dk5vM1ZGYWhVeTlycHNDcUZvV2s3NmxWZFUya2JlYk1jUmRXVUgvbVgwdTUzdXcvMTY3aVR2MGtGRXExUFBjOUJicHpjTXZsNFlIMThuS21oU3FBaWM2YVQ2aG1rK3IwM2RjS2RSbHFKbEVWTXUvNUR2am1JYjVVbmtGTW91Y2NMbGFSSjI1M0VVWi9Vb1RPdnhEbDNmNzNhTkZaWG9GeDdxVGJHU1dGWTJsYTlxbk1xYlNOdnR0NzEweHRmS2VjVEJzeCtQenFicDdNTmR5ckNKQlhvYkF1bWQ1VGNNbGxTNTJNOU5WVDN3czVWNWN3T0ZUTzd2UGV0MDBoRlF1SlV1bW92OHAzTzk1a25rRk1vODYxdXBDMDNvbFVnVXgyM3JPYzhvUDNGYkVobGFoNGhqOXdZbmNMUXRLVjY1Z2dIcDlJMjhoYVY1NWsza05sZThQZTdXdDl1YzYwaE5vaTVCTktiN2dxa2Q0QXpOVlExRlBpWHpjNE9sVE5JemZ1R1FKbDdyRnhFYXV5SUJBV1NoZm40V2srN3F3bzd5Mk1wRDdLM1htMGFxeE9CQ2x0RXVUR0ZGV2hnMnJLaTBqTkx3bE5wNjNtTEtIemd6L3MyQW5tUjYxRUU2b2hBN3RSUUdhakw3T2hXeUhJR3FYbmZIb0hhVUdIL09EQUM2YlM5aHExdXBMbnZhMUdpY29LV000M1ZQNGhpSWQ0S2tSdGpwc2dPVHp0Ly9wOUlwMzhxYlQzdjY2ZC8vL0JhUFhZRTZtZ0R1Vk5EMWE3T1pSUFJwUFd0Q3Y0NmFWdnZONmFSdXNqVXJoLy93QS9PMFRwakJSSnRJSFhvVE5xNktyRGQrTmIzaFZNQnVZVnRSZ0Y5ZUdYTDkxdFRGOG1XNzlDMHk2ZWZSSXI5VTJuckF0MHYzN0Zta044R2FoTm96VzJnWUMvc1dKc2FhcityWmpxcG5FRnEzdXNOYmt3amJSUkM2NWp4QmVYQ05ZSEVSTlZ6TFcxL0lQSGM5bDVQY1BYV0MwNWoxWU0zOGhKRnNUSDJRc1ZoYVl1dCtVcWswem1WdG4wZmlEejlYcGo5RWxxQlZ0Y0xjd1ZxSFFlU0I5ZVpHcXJIZ1FyK1J6T2R0RFJuRlRJZGltNXQwMGpydURxcWhXc0M2UkVRTCszS09iMmdQcWkvOThacXpIcUJhYXoyaXkyMUVlOVlTLy9EdjBTaGg2V3RkMHJWTTVXMmRSK0lQSE52SEVqdHc1eVBBMm1CMWpRTzFDQmMwZXlYbFYyK0duV0k1anNiWDB4eWRtSWppS0FVMDJaTnlhck9oVFdKT3RPeVdjcjJnWWNsV2RmWmVMQVRJQkFnOFg5Q3QzMmUwc3N4T3dBQUFBQkpSVTVFcmtKZ2dnPT1cIiAvPlxuXG48IS0tIHJuYi1wbG90LWVuZCAtLT5cbiJ9 -->


<!-- rnb-plot-begin eyJoZWlnaHQiOjMuNzA4Mywid2lkdGgiOjYsImRwaSI6LTEsInNpemVfYmVoYXZpb3IiOjEsImNvbmRpdGlvbnMiOltdfQ== -->

<img src="data:image/png;base64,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" />

<!-- rnb-plot-end -->


<!-- rnb-output-end -->

<!-- rnb-chunk-end -->


<!-- rnb-text-begin -->


## Test of Independence of Errors


<!-- rnb-text-end -->


<!-- rnb-chunk-begin -->


<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1zb3VyY2UtYmVnaW4gZXlKa1lYUmhJam9pWUdCZ2NseHVjR0ZqYldGdU9qcHdYMnh2WVdRb1hDSnNiWFJsYzNSY0lpbGNibVIzZEdWemRDaHRiSEpmZEdWemRDbGNibUJnWUNKOSAtLT5cblxuYGBgclxucGFjbWFuOjpwX2xvYWQoXCJsbXRlc3RcIilcbmR3dGVzdChtbHJfdGVzdClcbmBgYFxuXG48IS0tIHJuYi1zb3VyY2UtZW5kIC0tPlxuIn0= -->


<!-- rnb-source-begin eyJkYXRhIjoiYGBgclxucGFjbWFuOjpwX2xvYWQoXCJsbXRlc3RcIilcbmR3dGVzdChtbHJfdGVzdClcbmBgYCJ9 -->

```r
pacman::p_load("lmtest")
dwtest(mlr_test)
```

<!-- rnb-source-end -->


<!-- rnb-output-end -->

<!-- rnb-output-begin eyJkYXRhIjoiXG5cdER1cmJpbi1XYXRzb24gdGVzdFxuXG5kYXRhOiAgbWxyX3Rlc3RcbkRXID0gMi4wMDcxLCBwLXZhbHVlID0gMC41MDYxXG5hbHRlcm5hdGl2ZSBoeXBvdGhlc2lzOiB0cnVlIGF1dG9jb3JyZWxhdGlvbiBpcyBncmVhdGVyIHRoYW4gMFxuIn0= -->

```

	Durbin-Watson test

data:  mlr_test
DW = 2.0071, p-value = 0.5061
alternative hypothesis: true autocorrelation is greater than 0
```



<!-- rnb-output-end -->

<!-- rnb-chunk-end -->


<!-- rnb-text-begin -->


# Quantitative Validation of Assumptions


<!-- rnb-text-end -->


<!-- rnb-chunk-begin -->


<!-- rnb-output-begin eyJkYXRhIjoiXG48IS0tIHJuYi1zb3VyY2UtYmVnaW4gZXlKa1lYUmhJam9pWUdCZ2NseHVjR0ZqYldGdU9qcHdYMnh2WVdRb1hDSmpZWEpjSWlsY2JuWnBaaWh0YkhKZmRHVnpkQ2xjYm1CZ1lDSjkgLS0+XG5cbmBgYHJcbnBhY21hbjo6cF9sb2FkKFwiY2FyXCIpXG52aWYobWxyX3Rlc3QpXG5gYGBcblxuPCEtLSBybmItc291cmNlLWVuZCAtLT5cbiJ9 -->


<!-- rnb-source-begin eyJkYXRhIjoiYGBgclxucGFjbWFuOjpwX2xvYWQoXCJjYXJcIilcbnZpZihtbHJfdGVzdClcbmBgYCJ9 -->

```r
pacman::p_load("car")
vif(mlr_test)
```

<!-- rnb-source-end -->


<!-- rnb-output-end -->

<!-- rnb-output-begin eyJkYXRhIjoiTnVtYmVyT2ZPcmRlcnMgIEF2Z09yZGVyVmFsdWUgICAgICAgICAgTW9udGggXG4gICAgICAxLjEyOTY1NSAgICAgICAxLjAwMTMwNSAgICAgICAxLjEyODI5OCBcbiJ9 -->

```
NumberOfOrders  AvgOrderValue          Month 
      1.129655       1.001305       1.128298 
```



<!-- rnb-output-end -->

<!-- rnb-chunk-end -->


<!-- rnb-text-begin -->


# Interpretation of The results

## Academic Statement

## Business Analysis

## Limitations

<!-- rnb-text-end -->

