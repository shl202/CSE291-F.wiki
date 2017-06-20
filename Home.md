<i>Abstract</i>
Network embedding algorithms are powerful tools that can learn
latent feature representations of nodes and transform networks
into lower dimensional representations. Based on such network
embeddings or sets of representation vectors of nodes we can solve
a variety graph mining tasks through statistical machine learning
techniques. Some typical problems which have been solved eectively
based on network embeddings include network clustering,
link prediction and multilabel node classication [1], [4]. ough
the network embedding problem has been well studied, the existing
embedding methods still have limitations. For example, traditional
methods such as Isomap[8], Laplacian eigenmap[2], MDS[3], which
are based on eigendecomposition of a quadratic-size matrix are not
scalable so they cannot handle large networks in practice. Some
recent works those are graph-based methods have beer performance
and are scalable but they only work on specic types of
networks (unweighted networks only [1]) or do not perform well
on some networks in specic applications such as citation, protein
and blog networks [7], [4]. In this paper we propose an embedding
algorithm called BiasedWalk, which can be considered as an
extension of DeepWalk [1]. Our method can be applied for many
kinds of networks (including undirected and weighted ones) on a
wide range of network domains. e algorithm’s performance is
compared to the state-of-the-art network embedding methods on
various network datasets