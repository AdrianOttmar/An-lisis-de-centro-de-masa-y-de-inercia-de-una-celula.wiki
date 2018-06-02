Welcome to the An-lisis-de-centro-de-masa-y-de-inercia-de-una-celula wiki!
\documentclass[12pt]{article}
\usepackage{multicol} 
\usepackage[spanish]{babel}
\usepackage{natbib}
\usepackage{url}
\usepackage[utf8x]{inputenc}
\usepackage{amsmath}
\usepackage{graphicx}
\graphicspath{{images/}}
\usepackage{parskip}
\usepackage{fancyhdr}


\usepackage{vmargin}
\setmarginsrb{3 cm}{2.5 cm}{2.5 cm}{2.5 cm} {1 cm}{1.5 cm}{1 cm}{1.5 cm}
%\setmarginsrb{leftmargin}{topmargin}{rightmargin}{bottommargin}{headheight}{headsep}{footheight}{footskip}


\title{Analisis de centro de masa y momento de inercia en una célula}		% Title
\author{Autor 1 \\ Autor 2 \\ Autor 3}	% Author
\date{\today}							% Date

\makeatletter
\let\thetitle\@title
\let\theauthor\@author
\let\thedate\@date
\makeatother

\pagestyle{fancy}
\fancyhf{}
\lhead{\thetitle}
\cfoot{\thepage}


\begin{document}

%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%  INICIO PORTADA  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
\begin{titlepage}
	\centering
    \includegraphics[width=0.3\linewidth]{uaqlogo.png}\\[1.0 cm]
    \textsc{\LARGE Universidad Autónoma de Querétaro}\\[2.0 cm]
	\textsc{\Large Ingeniería en Nanotecnología}\\[0.5 cm]
	\textsc{\large Proyecto final de programación en C++}\\[0.5 cm]
	\rule{\linewidth}{0.2 mm} \\[0.4 cm]
	{ \huge \bfseries \thetitle}\\
	\rule{\linewidth}{0.2 mm} \\[1.5 cm]
	
 \begin{flushleft} \large
    \emph{}\\
	    Adrián Ottmar González Hernández\\
        Jorge Alejandro Arredondo Espindola
        
 \end{flushleft}
 
  \vfill
  {\large \thedate}

\end{titlepage}

\begin{abstract}
El proyecto integra conceptos que hasta cierto punto, son o han sido poco explorados...
\end{abstract}


\section{Objetivos}
Se busca lograr la aplicación directa del momento de incercia y centro de masa en una calula a traves de una programa diseñado y copilado dentro del lenguaje de programación C++.\\ 
Tener un mejor entendimiento del comportamiento de la célula dentro de un sistema fisico-químico, permite pensar en aún más aplicaciones de las que se pudiera proponer dentro de este artículo.

\section{Marco Teórico}
\begin{itemize}
\item Centro de masa\\
Es un punto geométrico en el espacio donde se compensa la cantidad de materia que se tiene desde ese punto a el resto de particulas o componentes de la unidad a analizar.\\
Lo interesante del centro de masa es que permite sustituir toda la masa del sistema en un solo punto dentro de un plano, lo que facilita cuestiones como las leyes de Newton las cuales solo son aplicables para sistemas de puntos.\\
En una sistema en donde solo tenemos un objeto, el centro de masa estaría definido por la posición de cada uno de sus puntos en X y en Y multiplicados por la masa en dicho punto, todo dividido entre la masa total, dando como resultado, las coordenadas del centro de masa.\\
\begin{center}
$X_{CM}=\frac{X_{1}m_{1}+X_{2}m_{2}+X_{i-n}m_{i-n}+X_{n}m_{n}}{m_{1}+m_{2}+m_{i-n}+m_{n}}$\vspace{.5 cm}
$Y_{CM}=\frac{Y_{1}m_{1}+Y_{2}m_{2}+Y_{i-n}m_{i-n}+Y_{n}m_{n}}{m_{1}+m_{2}+m_{i-n}+m_{n}}$

\begin{itemize}
\item CM= Centro de masa
\item m= Masa en ese punto
\item n= Número de puntos de la particula
\end{itemize}
\end{center}
En realidad el mismo concepto aplica cuando son multiples objetos de los cuales queremos sacar el centro de masa, simplemente sería repetir el procedimiento anterior con cada uno de los objetos.\\

\section{Momento de inercia}







\end{itemize}







\end{document}