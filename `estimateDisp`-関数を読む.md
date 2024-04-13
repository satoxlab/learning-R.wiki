

```
#  Estimating dispersion using weighted likelihood empirical Bayes.

[estimateDisp](https://rdrr.io/bioc/edgeR/man/estimateDisp.html) <- [function](https://rdrr.io/r/base/function.html)(y, [...](https://rdrr.io/r/base/dots.html))
[UseMethod](https://rdrr.io/r/base/UseMethod.html)("estimateDisp")

[estimateDisp.DGEList](https://rdrr.io/bioc/edgeR/man/estimateDisp.html) <- [function](https://rdrr.io/r/base/function.html)(y, design=[NULL](https://rdrr.io/r/base/NULL.html), prior.df=[NULL](https://rdrr.io/r/base/NULL.html), trend.method="locfit", tagwise=[TRUE](https://rdrr.io/r/base/logical.html), span=[NULL](https://rdrr.io/r/base/NULL.html), min.row.sum=5, grid.length=21, grid.range=[c](https://rdrr.io/r/base/c.html)(-10,10), robust=[FALSE](https://rdrr.io/r/base/logical.html), winsor.tail.p=[c](https://rdrr.io/r/base/c.html)(0.05,0.1), tol=1e-06, [...](https://rdrr.io/r/base/dots.html))
#  Yunshun Chen.
#  Created 16 March 2016. Last modified 16 Oct 2019.
{
	y <- [validDGEList](https://rdrr.io/bioc/edgeR/man/validDGEList.html)(y)
	[group](https://rdrr.io/r/grDevices/plotmath.html) <- y$samples$[group](https://rdrr.io/r/grDevices/plotmath.html)
	lib.size <- y$samples$lib.size * y$samples$norm.factors

	[if](https://rdrr.io/r/base/Control.html)([is.null](https://rdrr.io/r/base/NULL.html)(design)) {
		design <- y$design
	} [else](https://rdrr.io/r/base/Control.html) {
		y$design <- design
	}

	d <- [estimateDisp](https://rdrr.io/bioc/edgeR/man/estimateDisp.html)(y=y$counts, design=design, [group](https://rdrr.io/r/grDevices/plotmath.html)=[group](https://rdrr.io/r/grDevices/plotmath.html), lib.size=lib.size, [offset](https://rdrr.io/r/stats/offset.html)=[getOffset](https://rdrr.io/bioc/edgeR/man/getCounts.html)(y), prior.df=prior.df, trend.method=trend.method, tagwise=tagwise, span=span, min.row.sum=min.row.sum, grid.length=grid.length, grid.range=grid.range, robust=robust, winsor.tail.p=winsor.tail.p, tol=tol, [weights](https://rdrr.io/r/stats/weights.html)=y$[weights](https://rdrr.io/r/stats/weights.html), [...](https://rdrr.io/r/base/dots.html))

	y$common.dispersion <- d$common.dispersion
	y$trended.dispersion <- d$trended.dispersion
	[if](https://rdrr.io/r/base/Control.html)(tagwise) y$tagwise.dispersion <- d$tagwise.dispersion
	y$AveLogCPM <- [aveLogCPM](https://rdrr.io/bioc/edgeR/man/aveLogCPM.html)(y)
	y$trend.method <- trend.method
	y$prior.df <- d$prior.df
	y$prior.n <- d$prior.n
	y$span <- d$span
	y
}

[estimateDisp.SummarizedExperiment](https://rdrr.io/bioc/edgeR/man/estimateDisp.html) <- [function](https://rdrr.io/r/base/function.html)(y, design=[NULL](https://rdrr.io/r/base/NULL.html), prior.df=[NULL](https://rdrr.io/r/base/NULL.html), trend.method="locfit", tagwise=[TRUE](https://rdrr.io/r/base/logical.html), span=[NULL](https://rdrr.io/r/base/NULL.html), min.row.sum=5, grid.length=21, grid.range=[c](https://rdrr.io/r/base/c.html)(-10,10), robust=[FALSE](https://rdrr.io/r/base/logical.html), winsor.tail.p=[c](https://rdrr.io/r/base/c.html)(0.05,0.1), tol=1e-06, [...](https://rdrr.io/r/base/dots.html))
#  Yunshun Chen.
#  Created 19 March 2020. Last modified 19 March 2020.
{
	y <- [SE2DGEList](https://rdrr.io/bioc/edgeR/man/SE2DGEList.html)(y)
	y <- [estimateDisp.DGEList](https://rdrr.io/bioc/edgeR/man/estimateDisp.html)(y, design=design, prior.df=prior.df, trend.method=trend.method, tagwise=tagwise, span=span, min.row.sum=min.row.sum, grid.length=grid.length, grid.range=grid.range, robust=robust, winsor.tail.p=winsor.tail.p, tol=tol, [...](https://rdrr.io/r/base/dots.html))
	y
}

[estimateDisp.default](https://rdrr.io/bioc/edgeR/man/estimateDisp.html) <- [function](https://rdrr.io/r/base/function.html)(y, design=[NULL](https://rdrr.io/r/base/NULL.html), [group](https://rdrr.io/r/grDevices/plotmath.html)=[NULL](https://rdrr.io/r/base/NULL.html), lib.size=[NULL](https://rdrr.io/r/base/NULL.html), [offset](https://rdrr.io/r/stats/offset.html)=[NULL](https://rdrr.io/r/base/NULL.html), prior.df=[NULL](https://rdrr.io/r/base/NULL.html), trend.method="locfit", tagwise=[TRUE](https://rdrr.io/r/base/logical.html), span=[NULL](https://rdrr.io/r/base/NULL.html), min.row.sum=5, grid.length=21, grid.range=[c](https://rdrr.io/r/base/c.html)(-10,10), robust=[FALSE](https://rdrr.io/r/base/logical.html), winsor.tail.p=[c](https://rdrr.io/r/base/c.html)(0.05,0.1), tol=1e-06, [weights](https://rdrr.io/r/stats/weights.html)=[NULL](https://rdrr.io/r/base/NULL.html), [...](https://rdrr.io/r/base/dots.html))
#  Estimate common, trended and tagwise dispersions
#  Use GLM approach if design matrix is given and classic approach otherwise.
#  A matrix of likelihoods is computed for each gene at a set of dispersion grid points
#  and WLEB() is called for weighted likelihood empirical Bayes.
#  Yunshun Chen, Aaron Lun, Gordon Smyth.
#  Created July 2012. Last modified 16 Oct 2019.
{
#	Check y
	y <- [as.matrix](https://rdrr.io/r/base/matrix.html)(y)
	ntags <- [nrow](https://rdrr.io/r/base/nrow.html)(y)
	[if](https://rdrr.io/r/base/Control.html)(ntags==0) [return](https://rdrr.io/r/base/function.html)([list](https://rdrr.io/r/base/list.html)(span=span, prior.df=prior.df, prior.n=prior.n))
	nlibs <- [ncol](https://rdrr.io/r/base/nrow.html)(y)
	
#	Check trend.method
	trend.method <- [match.arg](https://rdrr.io/r/base/match.arg.html)(trend.method, [c](https://rdrr.io/r/base/c.html)("none", "loess", "locfit", "movingave", "locfit.mixed"))
	
#	Check group
	[if](https://rdrr.io/r/base/Control.html)([is.null](https://rdrr.io/r/base/NULL.html)([group](https://rdrr.io/r/grDevices/plotmath.html))) [group](https://rdrr.io/r/grDevices/plotmath.html) <- [rep](https://rdrr.io/r/base/rep.html)(1, nlibs)
	[if](https://rdrr.io/r/base/Control.html)([length](https://rdrr.io/r/base/length.html)([group](https://rdrr.io/r/grDevices/plotmath.html))!=nlibs) [stop](https://rdrr.io/r/base/stop.html)("Incorrect length of group.")
	[group](https://rdrr.io/r/grDevices/plotmath.html) <- [dropEmptyLevels](https://rdrr.io/bioc/edgeR/man/dropEmptyLevels.html)([group](https://rdrr.io/r/grDevices/plotmath.html))

#	Check lib.size
	[if](https://rdrr.io/r/base/Control.html)([is.null](https://rdrr.io/r/base/NULL.html)(lib.size)) lib.size <- [colSums](https://rdrr.io/r/base/colSums.html)(y)
	[if](https://rdrr.io/r/base/Control.html)([length](https://rdrr.io/r/base/length.html)(lib.size)!=nlibs) [stop](https://rdrr.io/r/base/stop.html)("Incorrect length of lib.size.")
	
#	Check offset
	[offset](https://rdrr.io/r/stats/offset.html) <- [.compressOffsets](https://rdrr.io/bioc/edgeR/src/R/makeCompressedMatrix.R)(y, lib.size=lib.size, [offset](https://rdrr.io/r/stats/offset.html)=[offset](https://rdrr.io/r/stats/offset.html))

#	Check weights
	[weights](https://rdrr.io/r/stats/weights.html) <- [.compressWeights](https://rdrr.io/bioc/edgeR/src/R/makeCompressedMatrix.R)(y, [weights](https://rdrr.io/r/stats/weights.html))

#	Check for genes with small counts
	sel <- [rowSums](https://rdrr.io/r/base/colSums.html)(y) >= min.row.sum
	sely <- [.subsetMatrixWithoutCopying](https://rdrr.io/bioc/edgeR/src/R/estimateDisp.R)(y, i=sel)
	seloffset <- [.subsetMatrixWithoutCopying](https://rdrr.io/bioc/edgeR/src/R/estimateDisp.R)([offset](https://rdrr.io/r/stats/offset.html), i=sel)
	selweights <- [.subsetMatrixWithoutCopying](https://rdrr.io/bioc/edgeR/src/R/estimateDisp.R)([weights](https://rdrr.io/r/stats/weights.html), i=sel)
	
#	Spline points
	spline.pts <- [seq](https://rdrr.io/r/base/seq.html)(from=grid.range[1], to=grid.range[2], length.out=grid.length)
	spline.disp <- 0.1 * 2^spline.pts
	grid.vals <- spline.disp/(1+spline.disp)
	l0 <- [matrix](https://rdrr.io/r/base/matrix.html)(0, [sum](https://rdrr.io/r/base/sum.html)(sel), grid.length)

#	Classic edgeR
	[if](https://rdrr.io/r/base/Control.html)([is.null](https://rdrr.io/r/base/NULL.html)(design)){
		# One way
		[message](https://rdrr.io/r/base/message.html)("Using classic mode.")
		[if](https://rdrr.io/r/base/Control.html)([length](https://rdrr.io/r/base/length.html)([levels](https://rdrr.io/r/base/levels.html)([group](https://rdrr.io/r/grDevices/plotmath.html)))==1)
			design <- [matrix](https://rdrr.io/r/base/matrix.html)(1, nlibs, 1)
		[else](https://rdrr.io/r/base/Control.html)
			design <- [model.matrix](https://rdrr.io/r/stats/model.matrix.html)(~[group](https://rdrr.io/r/grDevices/plotmath.html))
		[if](https://rdrr.io/r/base/Control.html)( [all](https://rdrr.io/r/base/all.html)([tabulate](https://rdrr.io/r/base/tabulate.html)([group](https://rdrr.io/r/grDevices/plotmath.html))<=1) ) {
			[warning](https://rdrr.io/r/base/warning.html)("There is no replication, setting dispersion to NA.")
			[return](https://rdrr.io/r/base/function.html)([list](https://rdrr.io/r/base/list.html)(common.dispersion=[NA_real_](https://rdrr.io/r/base/NA.html), trended.dispersion=[NA_real_](https://rdrr.io/r/base/NA.html), tagwise.dispersion=[NA_real_](https://rdrr.io/r/base/NA.html)))
		}
		
		eq <- [equalizeLibSizes](https://rdrr.io/bioc/edgeR/man/equalizeLibSizes.html)(y, [group](https://rdrr.io/r/grDevices/plotmath.html)=[group](https://rdrr.io/r/grDevices/plotmath.html), dispersion=0.01, lib.size=lib.size)
		y.pseudo <- eq$pseudo.counts[sel, , [drop](https://rdrr.io/r/base/drop.html)=[FALSE](https://rdrr.io/r/base/logical.html)]
		y.split <- [splitIntoGroups](https://rdrr.io/bioc/edgeR/man/splitIntoGroups.html)(y.pseudo, [group](https://rdrr.io/r/grDevices/plotmath.html)=[group](https://rdrr.io/r/grDevices/plotmath.html))
		delta <- [optimize](https://rdrr.io/r/stats/optimize.html)([commonCondLogLikDerDelta](https://rdrr.io/bioc/edgeR/man/commonCondLogLikDerDelta.html), interval=[c](https://rdrr.io/r/base/c.html)(1e-4,100/(100+1)), tol=tol, maximum=[TRUE](https://rdrr.io/r/base/logical.html), y=y.split, der=0)
		delta <- delta$maximum
		disp <- delta/(1-delta)

		eq <- [equalizeLibSizes](https://rdrr.io/bioc/edgeR/man/equalizeLibSizes.html)(y, [group](https://rdrr.io/r/grDevices/plotmath.html)=[group](https://rdrr.io/r/grDevices/plotmath.html), dispersion=disp, lib.size=lib.size)
		y.pseudo <- eq$pseudo.counts[sel, , [drop](https://rdrr.io/r/base/drop.html)=[FALSE](https://rdrr.io/r/base/logical.html)]
		y.split <- [splitIntoGroups](https://rdrr.io/bioc/edgeR/man/splitIntoGroups.html)(y.pseudo, [group](https://rdrr.io/r/grDevices/plotmath.html)=[group](https://rdrr.io/r/grDevices/plotmath.html))
	
		[for](https://rdrr.io/r/base/Control.html)(j [in](https://rdrr.io/r/base/Control.html) 1:grid.length) [for](https://rdrr.io/r/base/Control.html)(i [in](https://rdrr.io/r/base/Control.html) 1:[length](https://rdrr.io/r/base/length.html)(y.split)) 
			l0[[](https://rdrr.io/r/base/Extract.html),j] <- [condLogLikDerDelta](https://rdrr.io/bioc/edgeR/man/condLogLikDerSize.html)(y.split[[](https://rdrr.io/r/base/Extract.html)[i]], grid.vals[j], der=0) + l0[[](https://rdrr.io/r/base/Extract.html),j]
	}
	# GLM edgeR 
	[else](https://rdrr.io/r/base/Control.html) {
		design <- [as.matrix](https://rdrr.io/r/base/matrix.html)(design)
		[if](https://rdrr.io/r/base/Control.html)([ncol](https://rdrr.io/r/base/nrow.html)(design) >= nlibs) {
			[warning](https://rdrr.io/r/base/warning.html)("No residual df: setting dispersion to NA")
			[return](https://rdrr.io/r/base/function.html)([list](https://rdrr.io/r/base/list.html)(common.dispersion=[NA_real_](https://rdrr.io/r/base/NA.html), trended.dispersion=[NA_real_](https://rdrr.io/r/base/NA.html), tagwise.dispersion=[NA_real_](https://rdrr.io/r/base/NA.html)))
		}

		# Identify which observations have means of zero (weights aren't needed here).
		glmfit <- [glmFit](https://rdrr.io/bioc/edgeR/man/glmfit.html)(sely, design, [offset](https://rdrr.io/r/stats/offset.html)=seloffset, dispersion=0.05, prior.count=0)
		zerofit <- (glmfit$counts < 1e-4 & glmfit$[fitted.values](https://rdrr.io/r/stats/fitted.values.html) < 1e-4)
		by.group <- [.comboGroups](https://rdrr.io/bioc/edgeR/src/R/residDF.R)(zerofit)

		for (subg [in](https://rdrr.io/r/base/Control.html) by.group) { 
			cur.nzero <- !zerofit[subg[1],]
			if (![any](https://rdrr.io/r/base/any.html)(cur.nzero)) { [next](https://rdrr.io/r/base/Control.html) } 

			# Removing samples with zero means from design, to avoid attempts to converge to -Inf.
			if ([all](https://rdrr.io/r/base/all.html)(cur.nzero)) { 
				redesign <- design
			} [else](https://rdrr.io/r/base/Control.html) {
				redesign <- design[cur.nzero,,[drop](https://rdrr.io/r/base/drop.html)=[FALSE](https://rdrr.io/r/base/logical.html)]
				QR <- [qr](https://rdrr.io/r/base/qr.html)(redesign)
				redesign <- redesign[[](https://rdrr.io/r/base/Extract.html),QR$pivot[1:QR$[rank](https://rdrr.io/r/base/rank.html)],[drop](https://rdrr.io/r/base/drop.html)=[FALSE](https://rdrr.io/r/base/logical.html)]
				if ([nrow](https://rdrr.io/r/base/nrow.html)(redesign) == [ncol](https://rdrr.io/r/base/nrow.html)(redesign)) { [next](https://rdrr.io/r/base/Control.html) }
			}

			cury <- [.subsetMatrixWithoutCopying](https://rdrr.io/bioc/edgeR/src/R/estimateDisp.R)(sely, i=subg, j=cur.nzero)
			curo <- [.subsetMatrixWithoutCopying](https://rdrr.io/bioc/edgeR/src/R/estimateDisp.R)(seloffset, i=subg, j=cur.nzero)
			curw <- [.subsetMatrixWithoutCopying](https://rdrr.io/bioc/edgeR/src/R/estimateDisp.R)(selweights, i=subg, j=cur.nzero)

			# Using the last fit to hot-start the next fit
			last.beta <- [NULL](https://rdrr.io/r/base/NULL.html)
			[for](https://rdrr.io/r/base/Control.html)(i [in](https://rdrr.io/r/base/Control.html) [seq_len](https://rdrr.io/r/base/seq.html)(grid.length)) {
				out <- [adjustedProfileLik](https://rdrr.io/bioc/edgeR/man/adjustedProfileLik.html)(spline.disp[i], y=cury, design=redesign, 
					[offset](https://rdrr.io/r/stats/offset.html)=curo, [weights](https://rdrr.io/r/stats/weights.html)=curw, [start](https://rdrr.io/r/stats/start.html)=last.beta, get.coef=[TRUE](https://rdrr.io/r/base/logical.html))
				l0[subg,i] <- out$apl
				last.[beta](https://rdrr.io/r/base/Special.html) <- out$beta
			}
		}
	}

	# Calculate common dispersion
	overall <- [maximizeInterpolant](https://rdrr.io/bioc/edgeR/man/maximizeInterpolant.html)(spline.pts, [matrix](https://rdrr.io/r/base/matrix.html)([colSums](https://rdrr.io/r/base/colSums.html)(l0), [nrow](https://rdrr.io/r/base/nrow.html)=1))
	common.dispersion <- 0.1 * 2^overall

	# Allow dispersion trend?
	[if](https://rdrr.io/r/base/Control.html)(trend.method!="none"){
		AveLogCPM <- [aveLogCPM](https://rdrr.io/bioc/edgeR/man/aveLogCPM.html)(y, lib.size=lib.size, dispersion=common.dispersion, [weights](https://rdrr.io/r/stats/weights.html)=[weights](https://rdrr.io/r/stats/weights.html))
		out.1 <- [WLEB](https://rdrr.io/bioc/edgeR/man/WLEB.html)(theta=spline.pts, loglik=l0, covariate=AveLogCPM[sel], trend.method=trend.method, 
			span=span, overall=[FALSE](https://rdrr.io/r/base/logical.html), individual=[FALSE](https://rdrr.io/r/base/logical.html), m0.out=[TRUE](https://rdrr.io/r/base/logical.html))
		span <- out.1$span
		m0 <- out.1$shared.loglik
		disp.trend <- 0.1 * 2^out.1$trend
		trended.dispersion <- [rep](https://rdrr.io/r/base/rep.html)( disp.trend[which.min(AveLogCPM[sel])], ntags )
		trended.dispersion[sel] <- disp.trend
	} [else](https://rdrr.io/r/base/Control.html) {
		AveLogCPM <- [NULL](https://rdrr.io/r/base/NULL.html)
		m0 <- [matrix](https://rdrr.io/r/base/matrix.html)([colMeans](https://rdrr.io/r/base/colSums.html)(l0), ntags, [length](https://rdrr.io/r/base/length.html)(spline.pts), byrow=[TRUE](https://rdrr.io/r/base/logical.html))
		disp.trend <- common.dispersion
		trended.dispersion <- [NULL](https://rdrr.io/r/base/NULL.html)
	}
	
	# Are tagwise dispersions required?
	[if](https://rdrr.io/r/base/Control.html)(!tagwise) [return](https://rdrr.io/r/base/function.html)([list](https://rdrr.io/r/base/list.html)(common.dispersion=common.dispersion, trended.dispersion=trended.dispersion))

	# Calculate prior.df
	[if](https://rdrr.io/r/base/Control.html)([is.null](https://rdrr.io/r/base/NULL.html)(prior.df)){
		glmfit <- [glmFit](https://rdrr.io/bioc/edgeR/man/glmfit.html)(sely, [offset](https://rdrr.io/r/stats/offset.html)=seloffset, [weights](https://rdrr.io/r/stats/weights.html)=selweights, design=design, dispersion=disp.trend, prior.count=0)

		# Residual deviances
		[df.residual](https://rdrr.io/r/stats/df.residual.html) <- glmfit$[df.residual](https://rdrr.io/r/stats/df.residual.html)

		# Adjust df.residual for fitted values at zero
		zerofit <- (glmfit$counts < 1e-4 & glmfit$[fitted.values](https://rdrr.io/r/stats/fitted.values.html) < 1e-4)
		[df.residual](https://rdrr.io/r/stats/df.residual.html) <- [.residDF](https://rdrr.io/bioc/edgeR/src/R/residDF.R)(zerofit, design)

		# Empirical Bayes squeezing of the quasi-likelihood variance factors
		s2 <- glmfit$[deviance](https://rdrr.io/r/stats/deviance.html) / [df.residual](https://rdrr.io/r/stats/df.residual.html)
		s2[df.residual==0] <- 0
		s2 <- [pmax](https://rdrr.io/r/base/Extremes.html)(s2,0)
		s2.fit <- squeezeVar(s2, [df](https://rdrr.io/r/stats/Fdist.html)=[df.residual](https://rdrr.io/r/stats/df.residual.html), covariate=AveLogCPM[sel], robust=robust, winsor.tail.p=winsor.tail.p)
		prior.df <- s2.fit$df.prior
	}
	ncoefs <- [ncol](https://rdrr.io/r/base/nrow.html)(design)
	prior.n <- prior.df/(nlibs-ncoefs)

	# Initiate tagwise dispersions
	[if](https://rdrr.io/r/base/Control.html)(trend.method!="none")
		tagwise.dispersion <- trended.dispersion
	[else](https://rdrr.io/r/base/Control.html)
		tagwise.dispersion <- [rep](https://rdrr.io/r/base/rep.html)(common.dispersion, ntags)

	# Checking if the shrinkage is near-infinite.
	too.large <- prior.n > 1e6
	if (![all](https://rdrr.io/r/base/all.html)(too.large)) { 
		temp.n <- prior.n
		if ([any](https://rdrr.io/r/base/any.html)(too.large)) { 
			temp.n[too.large] <- 1e6 
		}

		# Estimating tagwise dispersions
		out.2 <- [WLEB](https://rdrr.io/bioc/edgeR/man/WLEB.html)(theta=spline.pts, loglik=l0, prior.n=temp.n, covariate=AveLogCPM[sel], 
			trend.method=trend.method, span=span, overall=[FALSE](https://rdrr.io/r/base/logical.html), trend=[FALSE](https://rdrr.io/r/base/logical.html), m0=m0)

		if (!robust) { 
			tagwise.dispersion[sel] <- 0.1 * 2^out.2$individual
		} [else](https://rdrr.io/r/base/Control.html) {
			tagwise.dispersion[[](https://rdrr.io/r/base/Extract.html)sel][!too.large] <- 0.1 * 2^out.2$individual[[](https://rdrr.io/r/base/Extract.html)!too.large]
		}
	}

	[if](https://rdrr.io/r/base/Control.html)(robust) {
		temp.df <- prior.df
		temp.n <- prior.n
		prior.df <- prior.n <- [rep](https://rdrr.io/r/base/rep.html)([Inf](https://rdrr.io/r/base/is.finite.html), ntags)
		prior.df[sel] <- temp.df
		prior.n[sel] <- temp.n
	}

	[list](https://rdrr.io/r/base/list.html)(common.dispersion=common.dispersion, trended.dispersion=trended.dispersion, tagwise.dispersion=tagwise.dispersion, span=span, prior.df=prior.df, prior.n=prior.n)
}


[WLEB](https://rdrr.io/bioc/edgeR/man/WLEB.html) <- [function](https://rdrr.io/r/base/function.html)(theta, loglik, prior.n=5, covariate=[NULL](https://rdrr.io/r/base/NULL.html), trend.method="locfit", span=[NULL](https://rdrr.io/r/base/NULL.html), 
	overall=[TRUE](https://rdrr.io/r/base/logical.html), trend=[TRUE](https://rdrr.io/r/base/logical.html), individual=[TRUE](https://rdrr.io/r/base/logical.html), m0=[NULL](https://rdrr.io/r/base/NULL.html), m0.out=[FALSE](https://rdrr.io/r/base/logical.html))
#  Weighted likelihood empirical Bayes for estimating a parameter vector theta
#  given log-likelihood values on a grid of theta values
#  Yunshun Chen, Gordon Smyth
#	Created July 2012. Last modified 16 Oct 2019.
{
#	Check loglik
	loglik <- [as.matrix](https://rdrr.io/r/base/matrix.html)(loglik)
	ntheta <- [ncol](https://rdrr.io/r/base/nrow.html)(loglik)
	ntags <- [nrow](https://rdrr.io/r/base/nrow.html)(loglik)

#	Check covariate and trend
	[if](https://rdrr.io/r/base/Control.html)([is.null](https://rdrr.io/r/base/NULL.html)(covariate))
		trend.method <- "none"
	[else](https://rdrr.io/r/base/Control.html)
		trend.method <- [match.arg](https://rdrr.io/r/base/match.arg.html)(trend.method, [c](https://rdrr.io/r/base/c.html)("none", "loess", "locfit", "movingave", "locfit.mixed"))

#	Set span
	[if](https://rdrr.io/r/base/Control.html)([is.null](https://rdrr.io/r/base/NULL.html)(span)) [if](https://rdrr.io/r/base/Control.html)(ntags<=50) span <- 1 [else](https://rdrr.io/r/base/Control.html) span <- 0.25+0.75*(50/ntags)^0.5

#	Output	
	out <- [list](https://rdrr.io/r/base/list.html)()
	out$span <- span

#	overall prior
	[if](https://rdrr.io/r/base/Control.html)(overall)
		out$overall <- [maximizeInterpolant](https://rdrr.io/bioc/edgeR/man/maximizeInterpolant.html)(theta, [matrix](https://rdrr.io/r/base/matrix.html)([colSums](https://rdrr.io/r/base/colSums.html)(loglik), [nrow](https://rdrr.io/r/base/nrow.html)=1))

#	trended prior
	[if](https://rdrr.io/r/base/Control.html)([is.null](https://rdrr.io/r/base/NULL.html)(m0))
	m0 <- [switch](https://rdrr.io/r/base/switch.html)(trend.method,
		"movingave" = {
			o <- [order](https://rdrr.io/r/base/order.html)(covariate)
			oo <- [order](https://rdrr.io/r/base/order.html)(o)
			[movingAverageByCol](https://rdrr.io/bioc/edgeR/man/movingAverageByCol.html)(loglik[o,], [width](https://rdrr.io/r/grid/grid-internal.html)=[floor](https://rdrr.io/r/base/Round.html)(span*ntags))[oo,]
		},
		"loess" = [loessByCol](https://rdrr.io/bioc/edgeR/man/loessByCol.html)(loglik, covariate, span=span)$[fitted.values](https://rdrr.io/r/stats/fitted.values.html),
		"locfit" = [locfitByCol](https://rdrr.io/bioc/edgeR/man/loessByCol.html)(loglik, covariate, span=span, degree=0),
		"locfit.mixed" = {
			deg0 <- [locfitByCol](https://rdrr.io/bioc/edgeR/man/loessByCol.html)(loglik, covariate, span=span, degree=0)
			deg1 <- [locfitByCol](https://rdrr.io/bioc/edgeR/man/loessByCol.html)(loglik, covariate, span=span, degree=1)
			r <- [range](https://rdrr.io/r/base/range.html)(covariate)
			w <- [pbeta](https://rdrr.io/r/stats/Beta.html)((covariate-r[1])/(r[2]-r[1]),shape1=2,shape2=2)
			w*deg0 + (1-w)*deg1
		},
		"none" = [matrix](https://rdrr.io/r/base/matrix.html)([colMeans](https://rdrr.io/r/base/colSums.html)(loglik), ntags, [length](https://rdrr.io/r/base/length.html)(theta), byrow=[TRUE](https://rdrr.io/r/base/logical.html))
	)

#	make sure each row of m0 is unimodal
	[if](https://rdrr.io/r/base/Control.html)(trend.method=="locfit.mixed"){
		[for](https://rdrr.io/r/base/Control.html)(i [in](https://rdrr.io/r/base/Control.html) [ncol](https://rdrr.io/r/base/nrow.html)(m0):3){
			diff1_m0 <- m0[[](https://rdrr.io/r/base/Extract.html),i] - m0[[](https://rdrr.io/r/base/Extract.html),i-1]
			diff2_m0 <- m0[[](https://rdrr.io/r/base/Extract.html),i-1] - m0[[](https://rdrr.io/r/base/Extract.html),i-2]
			k <- [which](https://rdrr.io/r/base/which.html)(diff1_m0>0 & diff2_m0<0)
			m0[k,1:(i-2)] <- m0[k,(i-1)]
		}
	}

	[if](https://rdrr.io/r/base/Control.html)(trend)
		out$trend <- [maximizeInterpolant](https://rdrr.io/bioc/edgeR/man/maximizeInterpolant.html)(theta, m0)

#	weighted empirical Bayes posterior estimates
	[if](https://rdrr.io/r/base/Control.html)(individual){
		[stopifnot](https://rdrr.io/r/base/stopifnot.html)([all](https://rdrr.io/r/base/all.html)([is.finite](https://rdrr.io/r/base/is.finite.html)(prior.n)))
		l0a <- loglik + prior.n*m0
		out$individual <- [maximizeInterpolant](https://rdrr.io/bioc/edgeR/man/maximizeInterpolant.html)(theta, l0a)
	}

	[if](https://rdrr.io/r/base/Control.html)(m0.out) out$shared.loglik <- m0

	out
}

[.subsetMatrixWithoutCopying](https://rdrr.io/bioc/edgeR/src/R/estimateDisp.R) <- [function](https://rdrr.io/r/base/function.html)(x, i, j) 
# This will attempt to subset the matrix without any copying if
# it detects that 'i' and 'j' don't modify the ordering of the matrix.
# This reduces the memory footprint for large matrices.
#
# written by Aaron Lun
# created 29 September 2016
# last modified 16 December 2018
{
	isokay <- [TRUE](https://rdrr.io/r/base/logical.html)
	if (![missing](https://rdrr.io/r/base/missing.html)(i)) {
		# Most flexible way of handling different types of subset vectors;
		# try it out and see if it gives the same results.
		[example](https://rdrr.io/r/utils/example.html) <- [cbind](https://rdrr.io/bioc/edgeR/man/cbind.html)([seq_len](https://rdrr.io/r/base/seq.html)([nrow](https://rdrr.io/r/base/nrow.html)(x)))
		[rownames](https://rdrr.io/r/base/colnames.html)([example](https://rdrr.io/r/utils/example.html)) <- [rownames](https://rdrr.io/r/base/colnames.html)(x)
		if (![identical](https://rdrr.io/r/base/identical.html)([example](https://rdrr.io/r/utils/example.html), [example](https://rdrr.io/r/utils/example.html)[i,,[drop](https://rdrr.io/r/base/drop.html)=[FALSE](https://rdrr.io/r/base/logical.html)])) isokay <- [FALSE](https://rdrr.io/r/base/logical.html)
	}
	if (![missing](https://rdrr.io/r/base/missing.html)(j)) {
		[example](https://rdrr.io/r/utils/example.html) <- [rbind](https://rdrr.io/r/base/cbind.html)([seq_len](https://rdrr.io/r/base/seq.html)([ncol](https://rdrr.io/r/base/nrow.html)(x)))
		[colnames](https://rdrr.io/r/base/colnames.html)([example](https://rdrr.io/r/utils/example.html)) <- [colnames](https://rdrr.io/r/base/colnames.html)(x)
		if (![identical](https://rdrr.io/r/base/identical.html)([example](https://rdrr.io/r/utils/example.html), [example](https://rdrr.io/r/utils/example.html)[[](https://rdrr.io/r/base/Extract.html),j,[drop](https://rdrr.io/r/base/drop.html)=[FALSE](https://rdrr.io/r/base/logical.html)])) isokay <- [FALSE](https://rdrr.io/r/base/logical.html)
	}

	if (isokay) {
		# Avoids copying if no modification incurred.
		[return](https://rdrr.io/r/base/function.html)(x)
	} [else](https://rdrr.io/r/base/Control.html) if (![missing](https://rdrr.io/r/base/missing.html)(i) && ![missing](https://rdrr.io/r/base/missing.html)(j)) {
		[return](https://rdrr.io/r/base/function.html)(x[i,j,[drop](https://rdrr.io/r/base/drop.html)=[FALSE](https://rdrr.io/r/base/logical.html)])
	} [else](https://rdrr.io/r/base/Control.html) if (![missing](https://rdrr.io/r/base/missing.html)(i)) {
		[return](https://rdrr.io/r/base/function.html)(x[i,,[drop](https://rdrr.io/r/base/drop.html)=[FALSE](https://rdrr.io/r/base/logical.html)])
	} [else](https://rdrr.io/r/base/Control.html) {
		[return](https://rdrr.io/r/base/function.html)(x[[](https://rdrr.io/r/base/Extract.html),j,[drop](https://rdrr.io/r/base/drop.html)=[FALSE](https://rdrr.io/r/base/logical.html)])
	}
}
```
