pioHdr("My new cool function",
#'  toPrint = c(
#'   `Cutoff for significance` = 0.05,
#'   `Statistical test` = "Fisher",
#'   `Multiple Hypothesis Correction` = TRUE,
#'   `Plots` = NA
#'  ),
#'  prefix = '\t-')
#'
#'  # Change colours -- balck text on orange background
#'  options('pio.header_bg_colour' = crayon::bgYellow)
#'  options('pio.header_fg_colour' = crayon::black)
#'  pioHdr("My new cool function")