パッケージバージョン
- edgeR_3.42.4
- limma_3.56.2

[ソースコード](https://github.com/satoxlab/learning-R/wiki/%E9%96%A2%E6%95%B0%E3%82%92%E8%AA%AD%E3%82%80:-estimateDisp#%E3%82%BD%E3%83%BC%E3%82%B9%E3%82%B3%E3%83%BC%E3%83%89)の表示は`edgeR::estimateDisp.default`を実行して得た。

#### 背景
common dispesionとtrended dispersionの違い　（[Aaron Lun](https://scholar.google.com.au/citations?user=usux2yUAAAAJ&hl=en)によるコメント）: https://support.bioconductor.org/p/110273/#110277




#### 引数
```
function (y, design = NULL, group = NULL, lib.size = NULL, offset = NULL, 
    prior.df = NULL, trend.method = "locfit", tagwise = TRUE, 
    span = NULL, min.row.sum = 5, grid.length = 21, grid.range = c(-10, 
        10), robust = FALSE, winsor.tail.p = c(0.05, 0.1), tol = 1e-06, 
    weights = NULL, ...) 
```
#### ブロック１
```
    y <- as.matrix(y)
    ntags <- nrow(y)
    if (ntags == 0) 
        return(list(span = span, prior.df = prior.df, prior.n = prior.n))
    nlibs <- ncol(y)
    trend.method <- match.arg(trend.method, c("none", "loess", 
        "locfit", "movingave", "locfit.mixed"))
    if (is.null(group)) 
        group <- rep(1, nlibs)
    if (length(group) != nlibs) 
        stop("Incorrect length of group.")
    group <- dropEmptyLevels(group)
    if (is.null(lib.size)) 
        lib.size <- colSums(y)
    if (length(lib.size) != nlibs) 
        stop("Incorrect length of lib.size.")
    offset <- .compressOffsets(y, lib.size = lib.size, offset = offset)
    weights <- .compressWeights(y, weights)
    sel <- rowSums(y) >= min.row.sum
    sely <- .subsetMatrixWithoutCopying(y, i = sel)
    seloffset <- .subsetMatrixWithoutCopying(offset, i = sel)
    selweights <- .subsetMatrixWithoutCopying(weights, i = sel)
    spline.pts <- seq(from = grid.range[1], to = grid.range[2], 
        length.out = grid.length)
    spline.disp <- 0.1 * 2^spline.pts
    grid.vals <- spline.disp/(1 + spline.disp)
    l0 <- matrix(0, sum(sel), grid.length)
```

ブロック2.1: 計画行列なし
```
    if (is.null(design)) {
        message("Using classic mode.")
        if (length(levels(group)) == 1) 
            design <- matrix(1, nlibs, 1)
        else design <- model.matrix(~group)
        if (all(tabulate(group) <= 1)) {
            warning("There is no replication, setting dispersion to NA.")
            return(list(common.dispersion = NA_real_, trended.dispersion = NA_real_, 
                tagwise.dispersion = NA_real_))
        }
        eq <- equalizeLibSizes(y, group = group, dispersion = 0.01, 
            lib.size = lib.size)
        y.pseudo <- eq$pseudo.counts[sel, , drop = FALSE]
        y.split <- splitIntoGroups(y.pseudo, group = group)
        delta <- optimize(commonCondLogLikDerDelta, interval = c(1e-04, 
            100/(100 + 1)), tol = tol, maximum = TRUE, y = y.split, 
            der = 0)
        delta <- delta$maximum
        disp <- delta/(1 - delta)
        eq <- equalizeLibSizes(y, group = group, dispersion = disp, 
            lib.size = lib.size)
        y.pseudo <- eq$pseudo.counts[sel, , drop = FALSE]
        y.split <- splitIntoGroups(y.pseudo, group = group)
        for (j in 1:grid.length) for (i in 1:length(y.split)) l0[, 
            j] <- condLogLikDerDelta(y.split[[i]], grid.vals[j], 
            der = 0) + l0[, j]
    }
```
ブロック２．２: 計画行列あり
```
    else {
        design <- as.matrix(design)
        if (ncol(design) >= nlibs) {
            warning("No residual df: setting dispersion to NA")
            return(list(common.dispersion = NA_real_, trended.dispersion = NA_real_, 
                tagwise.dispersion = NA_real_))
        }
        glmfit <- glmFit(sely, design, offset = seloffset, dispersion = 0.05, 
            prior.count = 0)
        zerofit <- (glmfit$counts < 1e-04 & glmfit$fitted.values < 
            1e-04)
        by.group <- .comboGroups(zerofit)
        for (subg in by.group) {
            cur.nzero <- !zerofit[subg[1], ]
            if (!any(cur.nzero)) {
                next
            }
            if (all(cur.nzero)) {
                redesign <- design
            }
            else {
                redesign <- design[cur.nzero, , drop = FALSE]
                QR <- qr(redesign)
                redesign <- redesign[, QR$pivot[1:QR$rank], drop = FALSE]
                if (nrow(redesign) == ncol(redesign)) {
                  next
                }
            }
            cury <- .subsetMatrixWithoutCopying(sely, i = subg, 
                j = cur.nzero)
            curo <- .subsetMatrixWithoutCopying(seloffset, i = subg, 
                j = cur.nzero)
            curw <- .subsetMatrixWithoutCopying(selweights, i = subg, 
                j = cur.nzero)
            last.beta <- NULL
            for (i in seq_len(grid.length)) {
                out <- adjustedProfileLik(spline.disp[i], y = cury, 
                  design = redesign, offset = curo, weights = curw, 
                  start = last.beta, get.coef = TRUE)
                l0[subg, i] <- out$apl
                last.beta <- out$beta
            }
        }
    }
```
ブロック３
```
    overall <- maximizeInterpolant(spline.pts, matrix(colSums(l0), 
        nrow = 1))
    common.dispersion <- 0.1 * 2^overall
```
ブロック４.1: `treand.method`指定済み
```
    if (trend.method != "none") {
        AveLogCPM <- aveLogCPM(y, lib.size = lib.size, dispersion = common.dispersion, 
            weights = weights)
        out.1 <- WLEB(theta = spline.pts, loglik = l0, covariate = AveLogCPM[sel], 
            trend.method = trend.method, span = span, overall = FALSE, 
            individual = FALSE, m0.out = TRUE)
        span <- out.1$span
        m0 <- out.1$shared.loglik
        disp.trend <- 0.1 * 2^out.1$trend
        trended.dispersion <- rep(disp.trend[which.min(AveLogCPM[sel])], 
            ntags)
        trended.dispersion[sel] <- disp.trend
    }
```
ブロック4.2: `treand.method`指定なし(`treand.method=none`)
```
    else {
        AveLogCPM <- NULL
        m0 <- matrix(colMeans(l0), ntags, length(spline.pts), 
            byrow = TRUE)
        disp.trend <- common.dispersion
        trended.dispersion <- NULL
    }
```
ブロック5.1: `tagwise = FALSE`
```
    if (!tagwise) 
        return(list(common.dispersion = common.dispersion, trended.dispersion = trended.dispersion))
```
ブロック6: デフォルト`prior.df=NULL`
```
    if (is.null(prior.df)) {
        glmfit <- glmFit(sely, offset = seloffset, weights = selweights, 
            design = design, dispersion = disp.trend, prior.count = 0)
        df.residual <- glmfit$df.residual
        zerofit <- (glmfit$counts < 1e-04 & glmfit$fitted.values < 
            1e-04)
        df.residual <- .residDF(zerofit, design)
        s2 <- glmfit$deviance/df.residual
        s2[df.residual == 0] <- 0
        s2 <- pmax(s2, 0)
        s2.fit <- squeezeVar(s2, df = df.residual, covariate = AveLogCPM[sel], 
            robust = robust, winsor.tail.p = winsor.tail.p)
        prior.df <- s2.fit$df.prior
    }
```
ブロック7
```
    ncoefs <- ncol(design)
    prior.n <- prior.df/(nlibs - ncoefs)
    if (trend.method != "none") 
        tagwise.dispersion <- trended.dispersion
    else tagwise.dispersion <- rep(common.dispersion, ntags)
    too.large <- prior.n > 1e+06
```
ブロック８
```
    if (!all(too.large)) {
        temp.n <- prior.n
        if (any(too.large)) {
            temp.n[too.large] <- 1e+06
        }
        out.2 <- WLEB(theta = spline.pts, loglik = l0, prior.n = temp.n, 
            covariate = AveLogCPM[sel], trend.method = trend.method, 
            span = span, overall = FALSE, trend = FALSE, m0 = m0)
        if (!robust) {
            tagwise.dispersion[sel] <- 0.1 * 2^out.2$individual
        }
        else {
            tagwise.dispersion[sel][!too.large] <- 0.1 * 2^out.2$individual[!too.large]
        }
    }
```
ブロック9
```
    if (robust) {
        temp.df <- prior.df
        temp.n <- prior.n
        prior.df <- prior.n <- rep(Inf, ntags)
        prior.df[sel] <- temp.df
        prior.n[sel] <- temp.n
    }
```
ブロック10: 戻り値
```
    list(common.dispersion = common.dispersion, trended.dispersion = trended.dispersion, 
        tagwise.dispersion = tagwise.dispersion, span = span, 
        prior.df = prior.df, prior.n = prior.n)
```





Arguments:
* y: matrix of counts, or a ‘DGEList’ object, or a ‘SummarizedExperiment’ object.
* design: numeric design matrix. Defaults to ‘model.matrix(~group)’ if ‘group’ is specified and otherwise to a single column of ones.

prior.df: prior degrees of freedom. It is used in calculating
          ‘prior.n’.

trend.method: method for estimating dispersion trend. Possible values
          are ‘"locfit"’ (default), ‘"none"’, ‘"movingave"’,
          ‘"loess"’ and ‘"locfit.mixed"’, which uses a polynomial
          of degree 1 for lowly expressed genes.

 tagwise: logical, should the tagwise dispersions be estimated?

    span: width of the smoothing window, as a proportion of the data
          set.

min.row.sum: numeric scalar giving a value for the filtering out of low
          abundance tags. Only tags with total sum of counts above this
          value are used. Low abundance tags can adversely affect the
          dispersion estimation, so this argument allows the user to
          select an appropriate filter threshold for the tag abundance.

grid.length: the number of points on which the interpolation is applied
          for each tag.

grid.range: the range of the grid points around the trend on a log2
          scale.

  robust: logical, should the estimation of ‘prior.df’ be robustified
          against hypervariable genes?

winsor.tail.p: numeric vector of length 1 or 2, giving left and right
          tail proportions of the deviances to Winsorize when
          estimating ‘prior.df’.

     tol: the desired accuracy, passed to ‘optimize’

   group: vector or factor giving the experimental group/condition for
          each library. Defaults to a vector of ones with length equal
          to the number of libraries.

lib.size: numeric vector giving the total count (sequence depth) for
          each library.

  offset: offset matrix for the log-linear model, as for ‘glmFit’.
          Defaults to the log-effective library sizes.

 weights: optional numeric matrix giving observation weights

     ...: other arguments that are not currently used.








### ソースコード

```
function (y, design = NULL, group = NULL, lib.size = NULL, offset = NULL, 
    prior.df = NULL, trend.method = "locfit", tagwise = TRUE, 
    span = NULL, min.row.sum = 5, grid.length = 21, grid.range = c(-10, 
        10), robust = FALSE, winsor.tail.p = c(0.05, 0.1), tol = 1e-06, 
    weights = NULL, ...) 
{
    y <- as.matrix(y)
    ntags <- nrow(y)
    if (ntags == 0) 
        return(list(span = span, prior.df = prior.df, prior.n = prior.n))
    nlibs <- ncol(y)
    trend.method <- match.arg(trend.method, c("none", "loess", 
        "locfit", "movingave", "locfit.mixed"))
    if (is.null(group)) 
        group <- rep(1, nlibs)
    if (length(group) != nlibs) 
        stop("Incorrect length of group.")
    group <- dropEmptyLevels(group)
    if (is.null(lib.size)) 
        lib.size <- colSums(y)
    if (length(lib.size) != nlibs) 
        stop("Incorrect length of lib.size.")
    offset <- .compressOffsets(y, lib.size = lib.size, offset = offset)
    weights <- .compressWeights(y, weights)
    sel <- rowSums(y) >= min.row.sum
    sely <- .subsetMatrixWithoutCopying(y, i = sel)
    seloffset <- .subsetMatrixWithoutCopying(offset, i = sel)
    selweights <- .subsetMatrixWithoutCopying(weights, i = sel)
    spline.pts <- seq(from = grid.range[1], to = grid.range[2], 
        length.out = grid.length)
    spline.disp <- 0.1 * 2^spline.pts
    grid.vals <- spline.disp/(1 + spline.disp)
    l0 <- matrix(0, sum(sel), grid.length)
    if (is.null(design)) {
        message("Using classic mode.")
        if (length(levels(group)) == 1) 
            design <- matrix(1, nlibs, 1)
        else design <- model.matrix(~group)
        if (all(tabulate(group) <= 1)) {
            warning("There is no replication, setting dispersion to NA.")
            return(list(common.dispersion = NA_real_, trended.dispersion = NA_real_, 
                tagwise.dispersion = NA_real_))
        }
        eq <- equalizeLibSizes(y, group = group, dispersion = 0.01, 
            lib.size = lib.size)
        y.pseudo <- eq$pseudo.counts[sel, , drop = FALSE]
        y.split <- splitIntoGroups(y.pseudo, group = group)
        delta <- optimize(commonCondLogLikDerDelta, interval = c(1e-04, 
            100/(100 + 1)), tol = tol, maximum = TRUE, y = y.split, 
            der = 0)
        delta <- delta$maximum
        disp <- delta/(1 - delta)
        eq <- equalizeLibSizes(y, group = group, dispersion = disp, 
            lib.size = lib.size)
        y.pseudo <- eq$pseudo.counts[sel, , drop = FALSE]
        y.split <- splitIntoGroups(y.pseudo, group = group)
        for (j in 1:grid.length) for (i in 1:length(y.split)) l0[, 
            j] <- condLogLikDerDelta(y.split[[i]], grid.vals[j], 
            der = 0) + l0[, j]
    }
    else {
        design <- as.matrix(design)
        if (ncol(design) >= nlibs) {
            warning("No residual df: setting dispersion to NA")
            return(list(common.dispersion = NA_real_, trended.dispersion = NA_real_, 
                tagwise.dispersion = NA_real_))
        }
        glmfit <- glmFit(sely, design, offset = seloffset, dispersion = 0.05, 
            prior.count = 0)
        zerofit <- (glmfit$counts < 1e-04 & glmfit$fitted.values < 
            1e-04)
        by.group <- .comboGroups(zerofit)
        for (subg in by.group) {
            cur.nzero <- !zerofit[subg[1], ]
            if (!any(cur.nzero)) {
                next
            }
            if (all(cur.nzero)) {
                redesign <- design
            }
            else {
                redesign <- design[cur.nzero, , drop = FALSE]
                QR <- qr(redesign)
                redesign <- redesign[, QR$pivot[1:QR$rank], drop = FALSE]
                if (nrow(redesign) == ncol(redesign)) {
                  next
                }
            }
            cury <- .subsetMatrixWithoutCopying(sely, i = subg, 
                j = cur.nzero)
            curo <- .subsetMatrixWithoutCopying(seloffset, i = subg, 
                j = cur.nzero)
            curw <- .subsetMatrixWithoutCopying(selweights, i = subg, 
                j = cur.nzero)
            last.beta <- NULL
            for (i in seq_len(grid.length)) {
                out <- adjustedProfileLik(spline.disp[i], y = cury, 
                  design = redesign, offset = curo, weights = curw, 
                  start = last.beta, get.coef = TRUE)
                l0[subg, i] <- out$apl
                last.beta <- out$beta
            }
        }
    }
    overall <- maximizeInterpolant(spline.pts, matrix(colSums(l0), 
        nrow = 1))
    common.dispersion <- 0.1 * 2^overall
    if (trend.method != "none") {
        AveLogCPM <- aveLogCPM(y, lib.size = lib.size, dispersion = common.dispersion, 
            weights = weights)
        out.1 <- WLEB(theta = spline.pts, loglik = l0, covariate = AveLogCPM[sel], 
            trend.method = trend.method, span = span, overall = FALSE, 
            individual = FALSE, m0.out = TRUE)
        span <- out.1$span
        m0 <- out.1$shared.loglik
        disp.trend <- 0.1 * 2^out.1$trend
        trended.dispersion <- rep(disp.trend[which.min(AveLogCPM[sel])], 
            ntags)
        trended.dispersion[sel] <- disp.trend
    }
    else {
        AveLogCPM <- NULL
        m0 <- matrix(colMeans(l0), ntags, length(spline.pts), 
            byrow = TRUE)
        disp.trend <- common.dispersion
        trended.dispersion <- NULL
    }
    if (!tagwise) 
        return(list(common.dispersion = common.dispersion, trended.dispersion = trended.dispersion))
    if (is.null(prior.df)) {
        glmfit <- glmFit(sely, offset = seloffset, weights = selweights, 
            design = design, dispersion = disp.trend, prior.count = 0)
        df.residual <- glmfit$df.residual
        zerofit <- (glmfit$counts < 1e-04 & glmfit$fitted.values < 
            1e-04)
        df.residual <- .residDF(zerofit, design)
        s2 <- glmfit$deviance/df.residual
        s2[df.residual == 0] <- 0
        s2 <- pmax(s2, 0)
        s2.fit <- squeezeVar(s2, df = df.residual, covariate = AveLogCPM[sel], 
            robust = robust, winsor.tail.p = winsor.tail.p)
        prior.df <- s2.fit$df.prior
    }
    ncoefs <- ncol(design)
    prior.n <- prior.df/(nlibs - ncoefs)
    if (trend.method != "none") 
        tagwise.dispersion <- trended.dispersion
    else tagwise.dispersion <- rep(common.dispersion, ntags)
    too.large <- prior.n > 1e+06
    if (!all(too.large)) {
        temp.n <- prior.n
        if (any(too.large)) {
            temp.n[too.large] <- 1e+06
        }
        out.2 <- WLEB(theta = spline.pts, loglik = l0, prior.n = temp.n, 
            covariate = AveLogCPM[sel], trend.method = trend.method, 
            span = span, overall = FALSE, trend = FALSE, m0 = m0)
        if (!robust) {
            tagwise.dispersion[sel] <- 0.1 * 2^out.2$individual
        }
        else {
            tagwise.dispersion[sel][!too.large] <- 0.1 * 2^out.2$individual[!too.large]
        }
    }
    if (robust) {
        temp.df <- prior.df
        temp.n <- prior.n
        prior.df <- prior.n <- rep(Inf, ntags)
        prior.df[sel] <- temp.df
        prior.n[sel] <- temp.n
    }
    list(common.dispersion = common.dispersion, trended.dispersion = trended.dispersion, 
        tagwise.dispersion = tagwise.dispersion, span = span, 
        prior.df = prior.df, prior.n = prior.n)
}
<bytecode: 0x7fa5cad916a8>
<environment: namespace:edgeR> 
```
```
> estimateTagwiseDisp.default
function (y, group = NULL, lib.size = NULL, dispersion, AveLogCPM = NULL, 
    prior.df = 10, trend = "movingave", span = NULL, method = "grid", 
    grid.length = 11, grid.range = c(-6, 6), tol = 1e-06, verbose = FALSE, 
    ...) 
{
    y <- as.matrix(y)
    ntags <- nrow(y)
    nlibs <- ncol(y)
    if (is.null(group)) 
        group <- rep(1, nlibs)
    if (length(group) != nlibs) 
        stop("Incorrect length of group.")
    group <- dropEmptyLevels(group)
    if (is.null(lib.size)) 
        lib.size <- colSums(y)
    if (length(lib.size) != nlibs) 
        stop("Incorrect length of lib.size.")
    if (is.null(AveLogCPM)) 
        AveLogCPM <- aveLogCPM(y, lib.size = lib.size, dispersion = dispersion)
    trend <- match.arg(trend, c("none", "loess", "movingave", 
        "tricube"))
    if (trend == "tricube") 
        trend <- "loess"
    method <- match.arg(method, c("grid", "optimize"))
    eq <- equalizeLibSizes(y, group = group, dispersion = dispersion, 
        lib.size = lib.size)
    u <- splitIntoGroups(eq$pseudo.counts, group = group)
    delta <- rep(0, ntags)
    ngroups <- length(unique(group))
    prior.n <- prior.df/(nlibs - ngroups)
    if (method == "grid") {
        if (verbose) 
            message("Using interpolation to estimate tagwise dispersion. ")
        spline.pts <- seq(from = grid.range[1], to = grid.range[2], 
            length.out = grid.length)
        spline.disp <- dispersion * 2^spline.pts
        grid.vals <- spline.disp/(1 + spline.disp)
        l0 <- matrix(0, ntags, grid.length)
        for (j in 1:grid.length) for (i in 1:length(u)) l0[, 
            j] <- condLogLikDerDelta(u[[i]], grid.vals[j], der = 0L) + 
            l0[, j]
        if (is.null(span)) 
            if (trend == "movingave") 
                span <- 0.3
            else span <- 0.5
        m0 <- switch(trend, movingave = {
            o <- order(AveLogCPM)
            oo <- order(o)
            movingAverageByCol(l0[o, ], width = floor(span * 
                ntags))[oo, ]
        }, loess = loessByCol(l0, AveLogCPM, span = span)$fitted.values, 
            none = matrix(colMeans(l0), ntags, grid.length, byrow = TRUE))
        l0a <- l0 + prior.n * m0
        d <- maximizeInterpolant(spline.pts, l0a)
        tagwise.dispersion <- dispersion * 2^d
    }
    else {
        if (trend != "none") 
            stop("optimize method doesn't allow for abundance-dispersion trend")
        if (verbose) 
            message("Tagwise dispersion optimization begun, may be slow, progress reported every 100 tags")
        for (tag in seq_len(ntags)) {
            delta.this <- optimize(weightedCondLogLikDerDelta, 
                interval = c(1e-04, 100/(100 + 1)), tol = tol, 
                maximum = TRUE, y = u, tag = tag, ntags = ntags, 
                prior.n = prior.n, der = 0L)
            delta[tag] <- delta.this$maximum
            if (verbose) 
                if (tag%%100 == 0) 
                  message("tag ", tag)
        }
        tagwise.dispersion <- delta/(1 - delta)
    }
    if (verbose) 
        cat("\n")
    tagwise.dispersion
}
<bytecode: 0x7fbfa255f390>
<environment: namespace:edgeR>
> 
```


