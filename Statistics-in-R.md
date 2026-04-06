# Statistics in R

R supports statistical modeling like regression and ANOVA.

---

## Linear Regression
```R
df <- data.frame(Age=c(21,25,30), Score=c(90,85,88))
model <- lm(Score ~ Age, data=df)
summary(model)


##ANOVA
R
group <- factor(c("A","A","B","B"))
score <- c(85,90,78,82)
anova_model <- aov(score ~ group)
summary(anova_model)