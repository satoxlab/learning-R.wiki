
```
> estimateDisp.default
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


