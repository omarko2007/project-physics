Web VPython 3.2
scene.width = 900
scene.height = 600
scene.background = color.white
scene.title = "Oscillation of a Block on a Spring (No Gravity)\n"

plot_vel = True

wtext(text="<b>Controls:</b> ")

def on_run(b):
    run_all()

def on_reset(b):
    reset_all()

def on_vel(cb):
    global plot_vel
    plot_vel = cb.checked

button(text="RUN ALL", bind=on_run)
wtext(text="   ")
button(text="RESET", bind=on_reset)
wtext(text="   ")
checkbox(bind=on_vel, text="Plot velocity", checked=True)
wtext(text="\n\n")

gY = graph(title="Position vs Time: y(t)", width=800, height=300,
           xtitle="t (s)", ytitle="y (m)")
gV = graph(title="Velocity vs Time: v(t)", width=800, height=240,
           xtitle="t (s)", ytitle="v (m/s)")

cY = gcurve(graph=gY, color=color.red)
cV = gcurve(graph=gV, color=color.blue)

L0 = 0.20
L_init = 0.10
dt = 0.001

block_size = vector(0.12, 0.06, 0.12)

base = box(pos=vector(0,0,0), size=vector(0.18,0.02,0.18),
           color=color.gray(0.6))

spring = helix(pos=vector(0,0,0), axis=vector(0,L_init,0),
               radius=0.04, coils=20, thickness=0.01,
               color=color.gray(0.4))

block = box(pos=vector(0, L_init + block_size.y/2, 0),
            size=block_size, color=color.orange)

def reset_all():
    global cY, cV
    cY.delete()
    cV.delete()

    cY = gcurve(graph=gY, color=color.red)
    cV = gcurve(graph=gV, color=color.blue)

    spring.axis = vector(0, L_init, 0)
    block.pos = vector(0, L_init + block_size.y/2, 0)

def simulate(m, k):
    y_eq = L0
    y = L_init
    v = 0
    u = y - y_eq
    t = 0

    omega = sqrt(k/m)
    T_theory = 2*pi/omega
    t_end = max(4, 3.5*T_theory)

    while t < t_end:
        rate(1/dt)

        a = -(k/m)*u
        v += a*dt
        y += v*dt
        u = y - y_eq

        spring.axis = vector(0, y, 0)
        block.pos = vector(0, y + block_size.y/2, 0)

        cY.plot(t, y)

        if plot_vel:
            cV.plot(t, v)

        t += dt

def run_all():
    reset_all()
    simulate(0.06, 8)
