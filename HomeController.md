using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using Usermodel=NowItLastTry.Models.User;


namespace NowItLastTry.Controllers
{
    public class HomeController : Controller
    {
        private Usuario usuario = new Usuario();
        // GET: Home
        public ActionResult Index()
        {
            return View();
        }

        public ActionResult Userlist()
        {
            
            

            //ViewBag.listaenvio = new User().ListaUsuarios();

            
            return View(Usermodel.ListaUsuarios());
        }

        public ActionResult Listadistinta()
        {
            

            return View(new Usermodel().ListaUsuariosnostatic());
        }

        public ActionResult traerUsuario(int id=0)
        {


            ViewBag.id = id;


            return View(new Usermodel().oneUser()); 
        }

        public ActionResult grabarUsuario(int id)
        {

            return Redirect("~/home/index");
        }

        //------ultimas vistas

        public ActionResult Ver(int id)
        {
            return View(usuario.obtenerUSuario(id));
        }

        public ActionResult Mostrar()
        {
            return View(usuario.nuevaListaUsuarios());
        }

        public ActionResult Crud(int id=0)
        {
            return View();
        }
        
    }
}