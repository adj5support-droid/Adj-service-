<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>ADJ SERVICES | Home Appliance Repair & Service</title>

<meta name="description"
content="ADJ SERVICES - Professional Home Appliance Repair and Service Centre. AC, RO, Refrigerator, Washing Machine, Geyser, Chimney and Electrical Services.">

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,Helvetica,sans-serif;
}

html{
    scroll-behavior:smooth;
}

body{
    background:#f5f8fc;
    color:#172033;
    line-height:1.6;
}

/* HEADER */

header{
    position:sticky;
    top:0;
    z-index:999;
    background:#071a35;
    color:white;
    padding:12px 5%;
    display:flex;
    justify-content:space-between;
    align-items:center;
    box-shadow:0 3px 15px rgba(0,0,0,.18);
}

.logo-area{
    display:flex;
    align-items:center;
    gap:10px;
}

.logo-img{
    width:52px;
    height:52px;
    object-fit:contain;
    border-radius:8px;
    background:white;
}

.logo-text{
    font-size:21px;
    font-weight:800;
}

.logo-text span{
    color:#21c7ff;
}

nav{
    display:flex;
    gap:22px;
}

nav a{
    color:white;
    text-decoration:none;
    font-size:14px;
    font-weight:600;
}

nav a:hover{
    color:#21c7ff;
}

/* HERO */

.hero{
    min-height:570px;
    padding:85px 6%;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    color:white;
    background:
    radial-gradient(circle at top right,#0879b5 0%,transparent 35%),
    linear-gradient(135deg,#06162d,#064c78);
}

.hero-content{
    max-width:850px;
}

.badge{
    display:inline-block;
    padding:8px 15px;
    border-radius:30px;
    background:rgba(255,255,255,.12);
    border:1px solid rgba(255,255,255,.25);
    margin-bottom:18px;
    font-size:14px;
}

.hero h1{
    font-size:52px;
    line-height:1.15;
    margin-bottom:12px;
}

.hero h1 span{
    color:#21c7ff;
}

.hero h2{
    font-size:25px;
    margin-bottom:15px;
}

.hero p{
    max-width:720px;
    margin:auto;
    font-size:17px;
    color:#e3edf5;
}

.buttons{
    margin-top:28px;
}

.btn{
    display:inline-block;
    padding:14px 24px;
    border-radius:9px;
    text-decoration:none;
    font-weight:bold;
    margin:5px;
    transition:.2s;
}

.btn:hover{
    transform:translateY(-2px);
}

.call{
    background:#21c7ff;
    color:#06162d;
}

.whatsapp{
    background:#20b858;
    color:white;
}

/* SECTION */

section{
    padding:65px 6%;
}

.title{
    text-align:center;
    margin-bottom:38px;
}

.title h2{
    color:#071a35;
    font-size:32px;
    margin-bottom:8px;
}

.title p{
    color:#687386;
}

/* SERVICES */

.services{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
    gap:20px;
    max-width:1200px;
    margin:auto;
}

.card{
    background:white;
    border-radius:17px;
    padding:28px 20px;
    text-align:center;
    box-shadow:0 7px 25px rgba(9,35,65,.08);
    border:1px solid #edf1f6;
    transition:.25s;
}

.card:hover{
    transform:translateY(-7px);
    box-shadow:0 12px 30px rgba(9,35,65,.13);
}

.icon{
    width:70px;
    height:70px;
    display:flex;
    align-items:center;
    justify-content:center;
    margin:0 auto 15px;
    border-radius:50%;
    background:#eaf8ff;
    font-size:35px;
}

.card h3{
    color:#071a35;
    margin-bottom:8px;
}

.card p{
    color:#687386;
    font-size:14px;
}

/* TRUST */

.trust{
    background:#eef7fc;
}

.features{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
    gap:20px;
    max-width:1100px;
    margin:auto;
}

.feature{
    background:white;
    padding:27px 20px;
    border-radius:14px;
    text-align:center;
    box-shadow:0 5px 20px rgba(0,0,0,.06);
}

.feature-icon{
    font-size:35px;
    margin-bottom:10px;
}

.feature strong{
    display:block;
    color:#071a35;
    margin-bottom:5px;
}

/* BOOKING */

.booking{
    background:linear-gradient(135deg,#06162d,#064c78);
}

.booking .title h2{
    color:white;
}

.booking .title p{
    color:#dceaf3;
}

.booking-box{
    max-width:680px;
    margin:auto;
    padding:30px;
    background:white;
    border-radius:18px;
    box-shadow:0 15px 40px rgba(0,0,0,.2);
}

.booking-box h3{
    text-align:center;
    margin-bottom:18px;
    color:#071a35;
}

input,
select,
textarea{
    width:100%;
    padding:14px;
    margin:7px 0;
    border:1px solid #dce2e9;
    border-radius:8px;
    outline:none;
    font-size:15px;
}

input:focus,
select:focus,
textarea:focus{
    border-color:#21c7ff;
}

textarea{
    height:110px;
    resize:none;
}

.submit{
    width:100%;
    border:none;
    padding:15px;
    margin-top:8px;
    border-radius:8px;
    background:#20b858;
    color:white;
    font-size:16px;
    font-weight:bold;
    cursor:pointer;
}

/* ABOUT */

.about{
    max-width:1000px;
    margin:auto;
    text-align:center;
}

.about p{
    color:#687386;
    margin-bottom:12px;
}

/* CONTACT */

.contact{
    text-align:center;
}

.contact-box{
    max-width:800px;
    margin:auto;
    background:white;
    padding:35px 20px;
    border-radius:18px;
    box-shadow:0 7px 25px rgba(0,0,0,.07);
}

.contact-item{
    margin:10px 0;
    font-size:17px;
}

.contact-item strong{
    color:#071a35;
}

/* FOOTER */

footer{
    background:#040e1d;
    color:white;
    text-align:center;
    padding:35px 15px;
}

footer h3{
    font-size:22px;
    margin-bottom:7px;
}

footer p{
    color:#b8c4d0;
    font-size:13px;
    margin:4px;
}

/* FLOATING WHATSAPP */

.float-whatsapp{
    position:fixed;
    right:18px;
    bottom:18px;
    width:60px;
    height:60px;
    border-radius:50%;
    background:#20b858;
    color:white;
    display:flex;
    align-items:center;
    justify-content:center;
    text-decoration:none;
    font-size:28px;
    box-shadow:0 5px 20px rgba(0,0,0,.3);
    z-index:1000;
}

/* MOBILE */

@media(max-width:700px){

    header{
        padding:10px 4%;
    }

    .logo-img{
        width:43px;
        height:43px;
    }

    .logo-text{
        font-size:17px;
    }

    nav{
        display:none;
    }

    .hero{
        min-height:530px;
        padding:65px 5%;
    }

    .hero h1{
        font-size:37px;
    }

    .hero h2{
        font-size:21px;
    }

    .hero p{
        font-size:15px;
    }

    section{
        padding:50px 5%;
    }

    .title h2{
        font-size:27px;
    }

    .booking-box{
        padding:22px 17px;
    }
}

</style>
</head>

<body>


<!-- HEADER -->

<header>

    <div class="logo-area">

        <!--
        IMPORTANT:
        Apna original logo "logo.png" naam se
        isi folder me upload karna.
        -->

        <img src="logo.png"
             class="logo-img"
             alt="ADJ SERVICES Logo"
             onerror="this.style.display='none';">

        <div class="logo-text">
            ADJ <span>SERVICES</span>
        </div>

    </div>

    <nav>
        <a href="#home">Home</a>
        <a href="#services">Services</a>
        <a href="#about">About</a>
        <a href="#booking">Booking</a>
        <a href="#contact">Contact</a>
    </nav>

</header>


<!-- HERO -->

<section class="hero" id="home">

    <div class="hero-content">

        <div class="badge">
            🔧 Professional Home Appliance Service
        </div>

        <h1>
            ADJ <span>SERVICES</span>
        </h1>

        <h2>
            Home Appliance Repair & Service Centre
        </h2>

        <p>
            Reliable and affordable repair & service for
            AC, RO, Refrigerator, Washing Machine, Geyser,
            Chimney and Electrical appliances.
        </p>

        <div class="buttons">

            <a class="btn call"
               href="tel:8000683003">
                📞 Call Now
            </a>

            <a class="btn whatsapp"
               href="https://wa.me/918000683003?text=Hello%20ADJ%20SERVICES,%20I%20want%20to%20book%20a%20service."
               target="_blank">
                💬 WhatsApp
            </a>

        </div>

    </div>

</section>


<!-- SERVICES -->

<section id="services">

    <div class="title">

        <h2>Our Services</h2>

        <p>
            All your home appliance repair needs in one place
        </p>

    </div>


    <div class="services">


        <div class="card">

            <div class="icon">❄️</div>

            <h3>Air Conditioner</h3>

            <p>
                All type of AC repair, service,
                installation and copper piping work.
            </p>

        </div>


        <div class="card">

            <div class="icon">💧</div>

            <h3>RO Repair & Service</h3>

            <p>
                RO repair, servicing, filter replacement
                and installation.
            </p>

        </div>


        <div class="card">

            <div class="icon">🧺</div>

            <h3>Washing Machine</h3>

            <p>
                All type of washing machine repair
                and service.
            </p>

        </div>


        <div class="card">

            <div class="icon">🧊</div>

            <h3>Refrigerator</h3>

            <p>
                Single door, double door, deep freezer
                and water cooler service.
            </p>

        </div>


        <div class="card">

            <div class="icon">🔥</div>

            <h3>Geyser</h3>

            <p>
                Geyser repair, installation,
                maintenance and service.
            </p>

        </div>


        <div class="card">

            <div class="icon">🏠</div>

            <h3>Chimney</h3>

            <p>
                Chimney sales, installation,
                repair and service.
            </p>

        </div>


        <div class="card">

            <div class="icon">⚡</div>

            <h3>Electrical</h3>

            <p>
                Home electrical fitting,
                repair and maintenance.
            </p>

        </div>


        <div class="card">

            <div class="icon">🔧</div>

            <h3>Other Appliances</h3>

            <p>
                Contact us for other home appliance
                repair requirements.
            </p>

        </div>


    </div>

</section>


<!-- TRUST -->

<section class="trust">

    <div class="title">

        <h2>Why Choose ADJ SERVICES?</h2>

        <p>
            Service you can rely on
        </p>

    </div>


    <div class="features">


        <div class="feature">

            <div class="feature-icon">👨‍🔧</div>

            <strong>Professional Technicians</strong>

            <span>
                Skilled service professionals
            </span>

        </div>


        <div class="feature">

            <div class="feature-icon">⚡</div>

            <strong>Quick Response</strong>

            <span>
                Fast response to your service request
            </span>

        </div>


        <div class="feature">

            <div class="feature-icon">💰</div>

            <strong>Affordable Service</strong>

            <span>
                Reliable service at reasonable prices
            </span>

        </div>


        <div class="feature">

            <div class="feature-icon">📱</div>

            <strong>Easy Booking</strong>

            <span>
                Book your technician through WhatsApp
            </span>

        </div>


    </div>

</section>


<!-- ABOUT -->

<section id="about">

    <div class="title">

        <h2>About ADJ SERVICES</h2>

    </div>


    <div class="about">

        <p>
            <strong>
                ADJ HOME APPLIANCES REPAIR AND SERVICE CENTRE
            </strong>
        </p>

        <p>
            We provide professional home appliance repair
            and service for customers looking for reliable
            and affordable solutions.
        </p>

        <p>
            From AC and refrigerator to RO, washing machine,
            geyser, chimney and electrical services —
            ADJ SERVICES is here to help.
        </p>

    </div>

</section>


<!-- BOOKING -->

<section class="booking" id="booking">

    <div class="title">

        <h2>Book A Service</h2>

        <p>
            Fill the details and send your request on WhatsApp
        </p>

    </div>


    <div class="booking-box">

        <h3>Service Booking Form</h3>


        <input
            id="name"
            type="text"
            placeholder="Your Name">


        <input
            id="phone"
            type="tel"
            placeholder="Mobile Number">


        <select id="service">

            <option value="">
                Select Service
            </option>

            <option>
                Air Conditioner Repair & Service
            </option>

            <option>
                RO Repair & Service
            </option>

            <option>
                Washing Machine Repair
            </option>

            <option>
                Refrigerator Repair
            </option>

            <option>
                Geyser Repair & Service
            </option>

            <option>
                Chimney Repair & Service
            </option>

            <option>
                Electrical Service
            </option>

            <option>
                Other Service
            </option>

        </select>


        <textarea
            id="message"
            placeholder="Describe your appliance problem">
        </textarea>


        <button
            class="submit"
            onclick="bookService()">

            📲 Send Booking Request

        </button>

    </div>

</section>


<!-- CONTACT -->

<section id="contact">

    <div class="title">

        <h2>Contact Us</h2>

        <p>
            Get in touch with ADJ SERVICES
        </p>

    </div>


    <div class="contact-box">


        <div class="contact-item">

            📞
            <strong>8000683003</strong>

        </div>


        <div class="contact-item">

            🌐
            <strong>adjservices.in</strong>

        </div>


        <div class="buttons">

            <a
                class="btn call"
                href="tel:8000683003">

                📞 Call ADJ SERVICES

            </a>


            <a
                class="btn whatsapp"
                href="https://wa.me/918000683003"
                target="_blank">

                💬 WhatsApp Us

            </a>

        </div>

    </div>

</section>


<!-- FOOTER -->

<footer>

    <h3>
        ADJ SERVICES
    </h3>

    <p>
        ADJ HOME APPLIANCES REPAIR AND SERVICE CENTRE
    </p>

    <p>
        Affordable and reliable service
    </p>

    <p>
        © 2026 ADJ SERVICES. All Rights Reserved.
    </p>

</footer>


<!-- FLOATING WHATSAPP -->

<a
    class="float-whatsapp"
    href="https://wa.me/918000683003?text=Hello%20ADJ%20SERVICES,%20I%20want%20to%20book%20a%20service."
    target="_blank">

    💬

</a>


<script>

function bookService(){

    let name =
        document.getElementById("name").value.trim();

    let phone =
        document.getElementById("phone").value.trim();

    let service =
        document.getElementById("service").value;

    let message =
        document.getElementById("message").value.trim();


    if(name === "" || phone === "" || service === ""){

        alert(
            "Please fill Name, Mobile Number and Service."
        );

        return;
    }


    let text =
        "Hello ADJ SERVICES,%0A%0A" +

        "🔧 *SERVICE BOOKING*%0A" +

        "Name: " +
        encodeURIComponent(name) +
        "%0A" +

        "Mobile: " +
        encodeURIComponent(phone) +
        "%0A" +

        "Service: " +
        encodeURIComponent(service) +
        "%0A" +

        "Problem: " +
        encodeURIComponent(
            message || "Not specified"
        );


    window.open(
        "https://wa.me/918000683003?text=" +
        text,
        "_blank"
    );

}

</script>


</body>
</html>
