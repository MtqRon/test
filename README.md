# TexTemplate

## 書き方
### 参考文献

```
\cite{}
```

### 数式
"&="でイコールの位置を揃えられる
```
\begin{equation}
\begin{split}
  \sum_{下}^{上}中身, \quad n=0～N-1\\
\end{split}
\end{equation}
```

### matrix
```
\begin{bmatrix}
    a & b \\
    c & d
\end{bmatrix}
```



### 箇条書き
一行開けると改行、二行開けると段落ができる。
//で改行
```
\begin{itemize}
    \item \begin{enumerate}
        \item 
    \end{enumerate}
\end{itemize}
```

### ソースコード(srcフォルダ)
```
\lstinputlisting[caption=,label=lst:]{path}
```

### 画像(figureフォルダ)
```
\begin{figure}[h]
    \centering
    \includegraphics[width=0.9*\linewidth]{figures/}
    \caption{}
    \label{fig:}
\end{figure}
```

### 改ページ
```
\newpage
\clearpage
```