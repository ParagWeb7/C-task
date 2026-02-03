# C-task

using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using StudentAPI.Models;
using static System.Runtime.InteropServices.JavaScript.JSType;


namespace StudentAPI.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class StudentController : ControllerBase
    {
        private readonly StudentDBContext contexd;

        public StudentController(StudentDBContext contexd)
        {
            this.contexd = contexd;
        }



        [HttpGet]
       public async Task<IActionResult> getallStudet()
        {
            var data =await contexd.student.ToListAsync();
            return Ok(data);
        }

        [HttpGet("{id}")]

        public async Task<IActionResult> getallStudet(int id)
        {
            var data = await contexd.student.FirstAsync();

            if ( data == null)
            {
                return NotFound();
            }

            return Ok (data);
        }


        [HttpPost]
        public async Task<IActionResult> PostStudent( Studs studs)
        {
            contexd.student.Add(studs);
            await contexd.SaveChangesAsync();
            return Ok();
        }


        [HttpPut("{id}")]

        public async Task<IActionResult> PutStudent(int id, Studs studs)
        {

            if (studs == null)
            {
                return NotFound();
            }

            contexd.Entry(studs).State = EntityState.Modified;
            contexd.SaveChanges();
            return Ok(studs);
        }

        [HttpDelete("{id}")]

        public async Task<IActionResult> DeleteStudetnt(int id)
        {
            var data = await contexd.student.FindAsync(id);
            if (data == null)
            {
                return NotFound();
            }

            contexd.student.Remove(data);
            contexd.SaveChanges();
            return Ok(data);
        }





















        //        [HttpGet]
        //        public ActionResult<List<Models.Studs>> GetAll() =>
        //            //StudentService.GetAll();
        //            StudentDBContext.GetAll();


        //        [HttpGet("{id}")]
        //        public ActionResult<Models.Studs> Get(int id)
        //        {
        //            var s = StudentService.Get(id);

        //            if (s == null)
        //                return NotFound();

        //            return s;
        //        }

        //        [HttpPost]
        //        public IActionResult Create(Studs s)
        //        {
        //            StudentService.Add(s);
        //            return CreatedAtAction(nameof(Get), new { id = s.StudentID }, s);

        //        }


        //        [HttpPut("{id}")]
        //        public IActionResult Update(int id, Studs s)
        //        {
        //            var existingStudent = StudentService.Get(id);
        //            if (existingStudent == null)
        //            {
        //                return NotFound($"Student with ID {id} not found.");
        //            }


        //            s.StudentID = id;

        //            StudentService.Update(s);

        //            return NoContent();
        //        }


        //        [HttpDelete("{id}")]
        //        public IActionResult Delete(int id)
        //        {
        //            var s = StudentService.Get(id);

        //            if (s is null)
        //                return NotFound();

        //            StudentService.Delete(id);

        //            return NoContent();
        //        }
    }
}


{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },

  "ConnectionStrings": {
    "DevConnection": "Data Source=DESKTOP-JI1AU0I\\SQLEXPRESS;Initial Catalog=master;Integrated Security=True;Trust Server Certificate=True"
  },

  "AllowedHosts": "*"

}


using System.ComponentModel.DataAnnotations;

namespace StudentAPI.Models
{
    public class Studs
    {
        [Key]
        public int StudentID { get; set; }
        public string? StudentName { get; set; }

        public int StudentAge { get; set; }
    }
}

using Microsoft.EntityFrameworkCore;

namespace StudentAPI.Models
{
    public class StudentDBContext : DbContext
    {
         public StudentDBContext(DbContextOptions options): base (options)
        {

        }      
        
        public DbSet<Studs> student { get; set; }
    }
}

using Microsoft.EntityFrameworkCore;
using StudentAPI.Models;

var builder = WebApplication.CreateBuilder(args);

// Add services to the container.

builder.Services.AddControllers();
// Learn more about configuring Swagger/OpenAPI at https://aka.ms/aspnetcore/swashbuckle
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var provider = builder.Services.BuildServiceProvider();
var config = provider.GetRequiredService<IConfiguration>();
builder.Services.AddDbContext<StudentDBContext>(x => x.UseSqlServer(config.GetConnectionString("DevConnection")));
//builder.Services.AddDbContext<StudentDBContext>(options => options.UseSqlServer(builder.Configuration.GetConnectionString("DevConnection")));

var app = builder.Build();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();

app.UseAuthorization();

app.MapControllers();

app.Run();
