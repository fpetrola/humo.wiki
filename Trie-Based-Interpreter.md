```java
package ar.net.fpetrola.humo.interpreter;

/**
 * Trie based Humo interpreter: lookup O(keyLen), no backward scan and just one main loop.
 */
public class TrieArrayInterpreter {

    public int parse(char[] buffer, int inputLength) {
        int maxNodes = inputLength * 2 + 1;
        int[] trie = new int[maxNodes * 128];
        int[] values = new int[maxNodes];
        int[] depthStack = new int[Math.min(buffer.length, inputLength * 6) * 3];
        int[] buildHistory = new int[buffer.length];
        int writePos = inputLength, readPos = 0, depth = 0, keyLength = 0, nodeCount = 1;
        int trieNode = 0, buildNode = 0;

        while (readPos!= inputLength) {
            char c = buffer[writePos++] = buffer[readPos++];

            if (c == '{') {
                int stackIndex = ++depth * 3;
                depthStack[stackIndex] = 0;
                depthStack[stackIndex + 1] = writePos - 1;
                depthStack[stackIndex + 2] = buildNode;
                keyLength = 0; trieNode = 0; buildNode = 0;
            } else if (c == '}') {
                int stackIndex = depth-- * 3;
                int returnPos = depthStack[stackIndex];
                if (returnPos!= 0 && (depth == 0 || depthStack[depth * 3]!= 0 || depthStack[depth * 3] < returnPos)) {
                    writePos--;
                    readPos = returnPos;
                } else {
                    int savedBuildNode = depthStack[stackIndex + 2];
                    if (savedBuildNode!= 0) values[savedBuildNode] = depthStack[stackIndex + 1] + 1;
                    buildNode = 0;
                }
                keyLength = 0; trieNode = 0;
            } else {
                keyLength++;
                buildHistory[writePos - 1] = buildNode;
                int trieIndex = buildNode * 128 + (c & 0x7F);
                if (trie[trieIndex] == 0) trie[trieIndex] = nodeCount++;
                buildNode = trie[trieIndex];

                if (trieNode >= 0) {
                    int nextNode = trie[trieNode * 128 + (c & 0x7F)];
                    if (nextNode!= 0) {
                        trieNode = nextNode;
                        if (values[trieNode]!= 0) {
                            int stackIndex = ++depth * 3;
                            depthStack[stackIndex] = readPos;
                            readPos = values[trieNode];
                            writePos-= keyLength;
                            buildNode = buildHistory[writePos];
                            keyLength = 0; trieNode = 0;
                        }
                    } else {
                        trieNode = -1; 
                    }
                }
            }
        }
        return writePos;
    }
}
```

```java
public class TrieArrayInterpreter {

    public int parse(char[] in, int l) {
        int mN = l * 2 + 1;
        int[] tr = new int[mN * 128];
        int[] v = new int[mN];
        int[] dS = new int[Math.min(in.length, l * 6) * 3];
        int[] h = new int[in.length];
        int w = l, r = 0, d = 0, k = 0, n = 1, t = 0, b = 0, i, m, p, s;

        while (r!= l) {
            char c = in[w++] = in[r++];

            if (c == '{') {
                i = ++d * 3;
                dS[i] = 0;
                dS[i + 1] = w - 1;
                dS[i + 2] = b;
                k = t = b = 0;
            } else if (c == '}') {
                i = d-- * 3;
                p = dS[i];
                if (p!= 0 && (d == 0 || dS[d * 3]!= 0 || dS[d * 3] < p)) {
                    w--;
                    r = p;
                } else {
                    s = dS[i + 2];
                    if (s!= 0) v[s] = dS[i + 1] + 1;
                    b = 0;
                }
                k = t = 0;
            } else {
                k++;
                h[w - 1] = b;
                i = b * 128 + (c & 0x7F);
                if (tr[i] == 0) tr[i] = n++;
                b = tr[i];

                if (t >= 0) {
                    m = tr[t * 128 + (c & 0x7F)];
                    if (m!= 0) {
                        t = m;
                        if (v[t]!= 0) {
                            i = ++d * 3;
                            dS[i] = r;
                            r = v[t];
                            w-= k;
                            b = h[w];
                            k = t = 0;
                        }
                    } else {
                        t = -1;
                    }
                }
            }
        }
        return w;
    }
}
```


```java
class H {
    void p(char[] a, int l) {
        for (int w = l, r = 0, d = l, k = l, z = 256, n = z, t = z, b = z, c, q[] = new int[l + 2 << 9], h[] = new int[a.length]; r != l; h[w] = b)
            if (((c = a[w++] = a[r++]) - 123 | 2) == 2) {
                b = t = z;
                if (c < 124) h[--d] = -w;
                else if ((c = h[d++]) > 0) {
                    r = c;
                    b = h[--w];
                } else q[h[~c]] = -c;
                k = w;
            } else {
                b = q[b += c = c % 128 + 1] += q[b] < 1 ? n += z : 0;
                if ((c = q[t = q[t + c]]) > l + 1) {
                    h[--d] = r;
                    r = c;
                    b = h[w = k];
                    t = z;
                }
            }
    }
}
```