# Olah Data Semarang
# WhatsApp : +6285227746673
# IG : @olahdatasemarang_
# Fit the mixture model Use fit_mixtur (mixtur) With (In) R Software
install.packages("mixtur")
library("mixtur")
# Estimate Fit the mixture model Use fit_mixtur (mixtur) With (In) R Software
fit_mixtur = read.csv("https://raw.githubusercontent.com/timbulwidodostp/fit_mixtur/main/fit_mixtur/fit_mixtur.csv",sep = ";")
fit_mixtur <- fit_mixtur(data = fit_mixtur, model = "3_component", unit = "radians", id_var = "id", response_var 
= "response", target_var = "target", non_target_var = "non_target", set_size_var = "set_size", condition_var = NULL)
head(fit_mixtur, 36)
# Fit the mixture model Use fit_mixtur (mixtur) With (In) R Software
# Olah Data Semarang
# WhatsApp : +6285227746673
# IG : @olahdatasemarang_
# Finished