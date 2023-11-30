### Pedersen Commitments Pairs for Blinding Factors and Values

This document provides an overview of an advanced cryptographic concept
involving two types of Pedersen commitments that are paired: PCBF
(Pedersen Commitment for Blinding Factors) and PCValue (Pedersen
Commitment for Values). It explores the mathematical foundation and
practical applications of these paired commitments in cryptographic
systems, including the use of a zero-based blinding factor in the PCBF
during operations on PCValue.

1\. Pedersen Commitments

Pedersen commitments are a cryptographic tool used for committing to a
chosen value while keeping it hidden, with the ability to reveal the
committed value later. They are widely used in various cryptographic
protocols to ensure data integrity and confidentiality.

1.1 PCBF (Pedersen Commitment for Blinding Factors)

The PCBF is a type of Pedersen commitment specifically designed to
securely handle blinding factors. Blinding factors are random values
used in cryptographic commitments to ensure that the actual value
remains hidden.

The mathematical representation of a PCBF commitment is expressed as:

[<img src="./uploads/media/image43.gif" style="width:0.73611in !important;height:0.16667in !important" />](http://www.sciweavers.org/tex2img.php?bc=Transparent&fc=Black&im=jpg&fs=100&ff=modern&edit=0&eq=C%20%3D%20g%5Ex%20%C2%B7%20h%5Er#0)

where:

-   [<img src="./uploads/media/image8.png" style="height:0.125in !important" />](https://www.codecogs.com/eqnedit.php?latex=g#0)
    > and
    > [<img src="./uploads/media/image2.png" style="height:0.125in !important" />](https://www.codecogs.com/eqnedit.php?latex=h#0)
    > are the public generators of the group

-   [<img src="./uploads/media/image16.png" style="height:0.125in !important" />](https://www.codecogs.com/eqnedit.php?latex=x#0)
    > is the blinding factor

-   [<img src="./uploads/media/image31.png" style="height:0.125in !important"/>](https://www.codecogs.com/eqnedit.php?latex=r#0)
    > is the value to be committed

1.2 PCValue (Pedersen Commitment for Values)

The PCValue commitment is used to securely commit to actual values such
as account balances or transaction amounts. Like PCBF, it utilizes a
blinding factor to maintain the confidentiality of the value.

The mathematical representation of a PCValue commitment is expressed as:

[<img src="./uploads/media/image40.gif" style="width:0.70833in !imprtant;height:0.16667in !important" />](http://www.sciweavers.org/tex2img.php?bc=Transparent&fc=Black&im=jpg&fs=100&ff=modern&edit=0&eq=C%20%3D%20g%5Ev%20%C2%B7%20h%5Er#0)

where:

-   [<img src="./uploads/media/image8.png" style="height:0.125in !important" />](https://www.codecogs.com/eqnedit.php?latex=g#0)
    > and
    > [<img src="./uploads/media/image2.png" style="height:0.125in !important" />](https://www.codecogs.com/eqnedit.php?latex=h#0)
    > are the public generators of the group

-   [<img src="./uploads/media/image36.png" style="height:0.125in !important"/>](https://www.codecogs.com/eqnedit.php?latex=v#0)
    > is the value to be committed

-   [<img src="./uploads/media/image31.png" style="height:0.125in !important"/>](https://www.codecogs.com/eqnedit.php?latex=r#0)
    > is the blinding factor

2\. Integration of PCBF and PCValue in Cryptographic Systems

In advanced cryptographic systems, PCBF and PCValue work together to
enhance security. While PCValue commitments secure actual values, PCBF
commitments manage the blinding factors, adding an additional layer of
security.

2.1 Mathematical Foundation

The mathematical foundation of Pedersen commitments relies on the
properties of cyclic groups and modular arithmetic. Both PCBF and
PCValue leverage these principles to secure data.

2.2 Updating the PCValue Commitment

Updating the PCValue commitment involves modifying its value while
maintaining the blinding factor associated with the original PCBF. This
process differs from the simple addition of
[<img src="./uploads/media/image37.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_1#0)
and
[<img src="./uploads/media/image42.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_2#0).

2.2.1 Updating the Blinding Factor

To update the blinding factor, the following steps are performed:

1.  Generate a random value: Choose a random value
    > [<img src="./uploads/media/image42.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_2#0)
    > to act as the new blinding factor component.

2.  Create a PCBF with zero blinding factor: Create a temporary PCBF
    > commitment using
    > [<img src="./uploads/media/image42.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_2#0)
    > as the blinding factor and zero as the value.

3.  Update the PCBF containing
    > [<img src="./uploads/media/image37.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_1#0):
    > Use Pedersen's AddMod operation to add the temporary PCBF
    > commitment to the original PCBF containing
    > [<img src="./uploads/media/image37.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_1#0).
    > This results in a modified PCBF with the updated blinding factor
    > [<img src="./uploads/media/image11.png" style="width:0.51389in !important;height:0.125in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_1%20%2B%20r_2#0).

<img src="./uploads/media/image41.png" style="width:6.5in !important;height:1.52778in !important" alt="graph LR A[Start] --&gt; B{Generate random blinding factor value r_2} B --&gt; C{Create PCBF with r_2 and 0 as blinding factor} C --&gt; D{Add temporary PCBF to original PCBF} D --&gt; E{Updates blinding factor: r_1 + r_2} E --&gt; F[&quot;End&quot;] " />

The diagram depicts the process of updating the blinding factor values
that will be used in a PCValue commitment using a zero-based blinding
factor. It involves generating a random value
[<img src="./uploads/media/image42.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_2#0),
creating a temporary PCBF with
[<img src="./uploads/media/image42.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_2#0)
and zero as the blinding factor, adding the temporary PCBF to the
original PCBF containing
[<img src="./uploads/media/image37.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_1#0),
and updating the PCBF value to
[<img src="./uploads/media/image11.png" style="width:0.51389in !important;height:0.125in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_1%20%2B%20r_2#0),
which is the new blinding factor for the updated PCValue commitment
value
[<img src="./uploads/media/image42.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_2#0),
creating a temporary PCBF with
[<img src="./uploads/media/image42.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_2#0)
and zero as the blinding factor, adding the temporary PCBF to the
original PCBF containing
[<img src="./uploads/media/image37.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_1#0),
and updating the PCBF value to
[<img src="./uploads/media/image11.png" style="width:0.51389in !important;height:0.125in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_1%20%2B%20r_2#0),
which is the new blinding factor for the updated PCValue commitment
value

2.2.2 Updating the Value

Once the blinding factor is updated, the PCValue commitment can be
updated accordingly:

1.  Calculate the new value: Determine the updated value
    > [<img src="./uploads/media/image13.png" style="width:0.30556in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=v_%7Bnew%7D#0)
    > by adding the original value
    > [<img src="./uploads/media/image26.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=v_1#0)
    > to the new value
    > [<img src="./uploads/media/image15.png" style="width:0.13889in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=v_2#0).

2.  Create the updated PCValue commitment: Use the blinding factor
    > [<img src="./uploads/media/image42.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_2#0)
    > and the new value
    > [<img src="./uploads/media/image13.png" style="width:0.30556in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=v_%7Bnew%7D#0)
    > to create the updated PCValue commitment
    > [<img src="./uploads/media/image17.png" style="width:0.45833in !important;height:0.15278in !important" />](https://www.codecogs.com/eqnedit.php?latex=CV_%7Bnew%7D#0).

3.  [<img src="./uploads/media/image42.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_2#0)
    > is added to
    > [<img src="./uploads/media/image37.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_1#0)
    > with the Pedersen addMod function.

<img src="./uploads/media/image48.png" style="width:6.41146in !important;height:2.3125in !important alt="graph LR A[Start] --&gt; B{Calculate new value: v_new = v_1 + v_2} B --&gt; C{Create updated PCValue commitment: C_V_new = g^v_new * h^r_2} C --&gt; D[&quot;End&quot;]" />

2.3 Opening the Updated Commitment

To retrieve the stored value from the updated PCValue commitment, the
original creator, who knows
[<img src="./uploads/media/image37.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_1#0),
can use it along with
[<img src="./uploads/media/image42.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_2#0)
to validate the commitment and decode the value.

1.  Decode the blinding factor: Use
    > [<img src="./uploads/media/image37.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_1#0)
    > and
    > [<img src="./uploads/media/image17.png" style="width:0.45833in !important;height:0.15278in !important" />](https://www.codecogs.com/eqnedit.php?latex=CV_%7Bnew%7D#0)
    > to decode the updated blinding factor
    > [<img src="./uploads/media/image11.png" style="width:0.51389in !important;height:0.125in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_1%20%2B%20r_2#0).

2.  Calculate the value: Once
    > [<img src="./uploads/media/image42.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_2#0)
    > is known, use it to calculate the stored value v from
    > [<img src="./uploads/media/image17.png" style="width:0.45833in !important;height:0.15278in !important" />](https://www.codecogs.com/eqnedit.php?latex=CV_%7Bnew%7D#0)
    > and
    > [<img src="./uploads/media/image37.png" style="width:0.125in !important;height:0.11111in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_1#0).

Mathematical Equations

The mathematical equations for updating the PCValue commitment are
summarized below:

-   Updating Blinding Factor:

[<img src="./uploads/media/image3.gif" style="width:1.125in !important;height:0.20833in !important" />](http://www.sciweavers.org/tex2img.php?bc=Transparent&fc=Black&im=jpg&fs=100&ff=modern&edit=0&eq=CB_%7Bnew%7D%20%3D%20g%5E0%20%C2%B7%20h%5E%7Br_2%7D#0)

[<img src="./uploads/media/image50.png" style="width:3.125in !important;height:0.16667in !important" />](https://www.codecogs.com/eqnedit.php?latex=CB_%7Bupdated%7D%20%3D%20PedersenAddMod(C_1%2C%20CB_%7Bnew%7D)#0)

-   Updating Value:

[<img src="./uploads/media/image10.png" style="width:1.11111in !important;height:0.125in !important" />](https://www.codecogs.com/eqnedit.php?latex=v_%7Bnew%7D%20%3D%20v_1%20%2B%20v_2#0)

[<img src="./uploads/media/image5.gif" style="width:1.45833in !important;height:0.16667in !important" />](http://www.sciweavers.org/tex2img.php?bc=Transparent&fc=Black&im=jpg&fs=100&ff=modern&edit=0&eq=CV_%7Bnew%7D%20%3D%20g%5E%7Bv_%7Bnew%7D%7D%20%C2%B7%20h%5E%7Br_%7Bnew%7D%7D#0)

-   Opening Updated Commitment:

[<img src="./uploads/media/image49.gif" style="width:1.54167in !important;height:0.20833in !important" />](http://www.sciweavers.org/tex2img.php?bc=Transparent&fc=Black&im=jpg&fs=100&ff=modern&edit=0&eq=CB_%7Bupdated%7D%20%3D%20g%5Ev%20%C2%B7%20h%5E%7Br_1%20%2B%20r_2%7D#0)

[<img src="./uploads/media/image44.png" style="width:2.34722in !important;height:0.18056in !important" />](https://www.codecogs.com/eqnedit.php?latex=r_2%20%3D%20DecodeValue(CB_%7Bupdated%7D)#0)

[<img src="./uploads/media/image47.gif" style="width:1.84722in !important;height:0.20833in !important" />](http://www.sciweavers.org/tex2img.php?bc=Transparent&fc=Black&im=jpg&fs=100&ff=modern&edit=0&eq=v%20%3D%20CV_%7Bnew%7D%20%C2%B7%20h%5E%7B-(r_1%20%2B%20r_2)%7D%20%3D%20g%5Ev#0)

2.4 Enhanced Blinding Using Key Derivation Function and Ethereum Public
Keys

To further augment the privacy and security aspects of the PCValue
commitments, an advanced technique involving a Key Derivation Function
(KDF) and dual encryption with Ethereum public keys has been introduced.
This method provides an additional layer of security, particularly
pertinent in the context of blockchain technology and cryptocurrency
transactions.

2.4.1 Key Derivation Function (KDF)

A KDF is employed to create a set of sophisticated encryption keys from
an initial secret value. This secret value, fundamental in the
encryption process, yields robust keys crucial for maintaining
transaction privacy and security.

2.4.2 Dual Encryption Process

Enhancing the blinding of PCValue commitments involves encrypting the
user's Ethereum wallet address, concatenated with a secret value from
the KDF. This concatenated string undergoes a two-step encryption
process:

-   First Layer of Encryption: Utilizing the user's public Ethereum key,
    > the first layer of encryption ensures that the data is
    > intrinsically linked to the user's identity within the Ethereum
    > network.

-   Second Layer of Encryption: To bolster security, the same string is
    > also encrypted using a backend or host’s public Ethereum key. This
    > dual-layer approach significantly enhances the commitment's
    > resilience against unauthorized access and potential security
    > threats.

2.4.3 Application in Initial Blinding Value

This encrypted value serves as the initial blinding value for the
PCValue commitment. By starting with an account balance of zero, it not
only secures the commitment but also preserves the confidentiality of
the account balance from the outset.

2.4.4 Consistency with PCBF

In line with ensuring comprehensive security, the same initial blinding
value is employed in the initial PCBF and its commitment value. This
harmonization between PCValue and PCBF guarantees that both the blinding
factors and the values they safeguard are enveloped within this enhanced
privacy framework.

Conclusion

Pedersen commitments, specifically the paired use of PCBF (Pedersen
Commitment for Blinding Factors) and PCValue (Pedersen Commitment for
Values), stand as a powerful cryptographic tool in the realm of data
security and confidentiality. These commitments allow for secure and
verifiable commitment to values while ensuring that only authorized
parties can reveal the committed values.

The integration of PCBF and PCValue in cryptographic systems has been
further advanced with the introduction of enhanced blinding techniques.
The use of a Key Derivation Function (KDF) combined with dual encryption
employing Ethereum public keys significantly elevates the security and
privacy of these commitments. This innovative approach ensures that both
the values (such as account balances) and the blinding factors (which
protect these values) are enveloped in a robust layer of privacy.

By encrypting the concatenated string of the user's Ethereum wallet
address and a secret KDF value with both the user’s and a backend/host’s
public keys, we achieve a dual-layered security mechanism. This not only
protects the PCValue commitments from unauthorized access but also
maintains the confidentiality of account balances from the onset. The
consistency of this enhanced blinding technique across both PCValue and
PCBF further strengthens the overall cryptographic system.

In conclusion, the use of paired PCBF and PCValue commitments,
complemented with advanced blinding techniques involving KDF and
Ethereum public keys, showcases a significant stride in cryptographic
innovation. This approach not only fortifies the privacy and security of
blockchain applications but also sets a new standard for confidentiality
in various cryptographic protocols, including zero-knowledge proofs and
anonymous credentials.
